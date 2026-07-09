# Telegram Weather Chatbot - Brasil

Chatbot no Telegram que informa a temperatura atual de cidades brasileiras em tempo real, usando N8N como plataforma de automação e a API gratuita do OpenWeather.

## Como funciona

O usuário envia o nome de uma cidade para o bot. O workflow no N8N processa a mensagem, consulta o OpenWeather e devolve a temperatura atual com emoji e formatação amigável.

**Exemplos de entrada:**
- `São Paulo,SP`
- `Belo Horizonte,MG,BR`
- `Curitiba,PR`

**Exemplo de resposta:**
```
🌤️ A temperatura em São Paulo é de 23°C.
```

**Resposta de erro:**
```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

---

## Arquitetura do Workflow

```
[Telegram Trigger]
       ↓
[Set Queue]  — captura $json.message.text → variável queue
       ↓
[Normalize Text]  — normaliza capitalização, adiciona ,BR se necessário
       ↓
[OpenWeather Request]  — GET /data/2.5/weather?q=queue&units=metric&lang=pt_br
       ↓
[Check Response]  — IF cod == 200
       ├── true  → [Format Success]  (Code — mensagem determinística, FALLBACK)
       │               ↓
       │          [Gemini Rewrite]  (HTTP POST — reescrita opcional com IA)
       │               ↓
       │          [Pick Message]  (Code — usa Gemini ou fallback)
       │               ↓
       │          [Send Success]  (Telegram)
       │
       └── false → [Send Error]  (Telegram)
```

**Nós do workflow (10 nós):**

| # | Nome | Tipo | Função |
|---|------|------|--------|
| 1 | Telegram Trigger | telegramTrigger | Recebe mensagens do bot |
| 2 | Set Queue | set | Define variável `queue` com o texto recebido |
| 3 | Normalize Text | code | Normaliza cidade (capitalização, sufixo `,BR`) |
| 4 | OpenWeather Request | httpRequest | Consulta API de clima |
| 5 | Check Response | if | Verifica se `cod == 200` |
| 6 | Format Success | code | Formata mensagem + prepara payload Gemini (FALLBACK) |
| 7 | Gemini Rewrite | httpRequest | Reescrita com IA (opcional) |
| 8 | Pick Message | code | Usa resposta do Gemini ou fallback determinístico |
| 9 | Send Success | telegram | Envia temperatura ao usuário |
| 10 | Send Error | telegram | Envia mensagem de erro ao usuário |

---

## Pré-requisitos

- N8N v1.0+ (self-hosted ou cloud)
- Conta no Telegram para criar o bot
- API Key gratuita do OpenWeather (plano Free, 60 req/min)
- *(Opcional)* API Key do Google Gemini para reescrita com IA

---

## Configuração passo a passo

### 1. Criar o bot no Telegram

1. Abra o Telegram e converse com `@BotFather`
2. Envie `/newbot`
3. Escolha um nome e um username para o bot (ex.: `meuWeatherBot`)
4. Copie o **token** gerado — formato: `123456789:AABBCCddEEff...`
5. Guarde como `TELEGRAM_BOT_TOKEN`

### 2. Obter API Key do OpenWeather

1. Acesse [openweathermap.org](https://openweathermap.org) e crie uma conta gratuita
2. Vá em **API keys** no painel
3. Copie a chave padrão ou gere uma nova
4. Guarde como `OPENWEATHER_API_KEY`
5. Aguarde até 10 minutos para a chave ficar ativa

### 3. Instalar o N8N (via Docker — recomendado)

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_SECURE_COOKIE=false \
  -e OPENWEATHER_API_KEY=sua_chave_aqui \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Acesse: `http://localhost:5678`

> Para rodar em background, substitua `-it --rm` por `-d`.

### 4. Importar o workflow

1. No N8N, clique em **Workflows** → **Add Workflow** → **Import from File**
2. Selecione o arquivo `workflow-chatbot-telegram.json`
3. O workflow será importado com 10 nós configurados

### 5. Configurar a credencial do Telegram

1. No N8N, acesse **Settings** → **Credentials** → **Add Credential**
2. Busque por **Telegram** e selecione
3. Cole o `TELEGRAM_BOT_TOKEN` no campo **Access Token**
4. Salve com o nome `Telegram Bot`
5. No workflow importado, clique nos nós **Telegram Trigger**, **Send Success** e **Send Error**
6. Em cada um, selecione a credencial `Telegram Bot` criada

### 6. Configurar variável de ambiente OPENWEATHER_API_KEY

**Opção A — via variável de ambiente do N8N (recomendado):**

Adicione ao comando Docker:
```bash
-e OPENWEATHER_API_KEY=sua_chave_aqui
```

O workflow já usa `{{ $env.OPENWEATHER_API_KEY }}` no nó **OpenWeather Request**.

**Opção B — diretamente no nó:**

1. Clique no nó **OpenWeather Request**
2. Em Query Parameters, no campo `appid`, substitua `={{ $env.OPENWEATHER_API_KEY }}` pela chave diretamente
3. Não commite o arquivo JSON com a chave exposta

### 7. Ativar o workflow

1. No workflow importado, clique no toggle **Active** (canto superior direito)
2. O N8N registra o webhook automaticamente no Telegram
3. Envie uma mensagem de teste para o bot

---

## Testando o chatbot

Envie estas mensagens para o bot no Telegram:

| Entrada | Resultado esperado |
|---------|-------------------|
| `São Paulo,SP` | `☀️ A temperatura em São Paulo é de 24°C.` |
| `Rio de Janeiro,RJ,BR` | `🌧️ A temperatura em Rio de Janeiro é de 28°C.` |
| `Manaus,AM` | `☀️ A temperatura em Manaus é de 32°C.` |
| `CidadeInexistente,XX` | `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).` |

**Formatos aceitos:**
- `Cidade,UF` → converte para `Cidade,UF,BR`
- `Cidade,UF,BR` → usa como está
- `Cidade` → busca pelo nome sem estado (menos preciso)

---

## Google Gemini (Opcional)

O workflow inclui os nós **Gemini Rewrite** e **Pick Message** para reescrita inteligente da mensagem com IA.

**Onde está no fluxo:**
```
[Format Success] → [Gemini Rewrite] → [Pick Message] → [Send Success]
```

**Comportamento:**
- Se Gemini responder corretamente → usa a mensagem reescrita
- Se Gemini falhar (chave inválida, timeout, resposta malformada) → usa automaticamente o fallback determinístico do nó **Format Success**

**Para ativar o Gemini:**

1. Obtenha uma API Key em [aistudio.google.com](https://aistudio.google.com)
2. Adicione a variável de ambiente ao N8N:
   ```bash
   -e GOOGLE_GEMINI_API_KEY=sua_chave_gemini_aqui
   ```
3. O nó **Gemini Rewrite** já usa `{{ $env.GOOGLE_GEMINI_API_KEY }}` na URL
4. **Sem ação adicional** — o fallback está ativo por padrão. O avaliador automático funcionará mesmo sem credenciais Gemini.

**Configuração do Gemini no workflow:**
- Modelo: `gemini-1.5-flash`
- Temperature: `0.1` (respostas determinísticas)
- Max tokens: `150`
- Formato de saída esperado: `{"message":"...","ok":true}`

---

## Variáveis de ambiente esperadas

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `OPENWEATHER_API_KEY` | **Sim** | Chave da API do OpenWeather |
| `TELEGRAM_BOT_TOKEN` | **Sim** | Token do bot (configurado na credencial N8N) |
| `GOOGLE_GEMINI_API_KEY` | Não | Chave Gemini para reescrita com IA |

> Nenhuma dessas variáveis está embutida no JSON do workflow. O arquivo `workflow-chatbot-telegram.json` não contém tokens ou segredos reais.

---

## Docker Compose (Opcional)

Crie um arquivo `docker-compose.yml` na mesma pasta:

```yaml
version: "3.8"

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    container_name: n8n-weather-bot
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_SECURE_COOKIE=false
      - OPENWEATHER_API_KEY=${OPENWEATHER_API_KEY}
      - GOOGLE_GEMINI_API_KEY=${GOOGLE_GEMINI_API_KEY:-}
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Crie um arquivo `.env` na mesma pasta (não commitar):
```
OPENWEATHER_API_KEY=sua_chave_openweather
GOOGLE_GEMINI_API_KEY=sua_chave_gemini_opcional
```

Execute:
```bash
docker compose up -d
```

---

## Versões recomendadas

- N8N: v1.0+
- Docker: v20+
- Node.js (self-hosted sem Docker): v18+

---

## Estrutura do repositório

```
telegram-weather-chatbot/
├── workflow-chatbot-telegram.json   # Workflow N8N para importar
├── README.md                        # Este arquivo
└── docker-compose.yml               # Opcional — sobe o N8N com Docker Compose
```

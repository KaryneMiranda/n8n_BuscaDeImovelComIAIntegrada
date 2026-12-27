# AI Real Estate Email Assistant (n8n)

An n8n workflow that reads incoming emails from property seekers, answers them automatically with an AI agent, and records qualified leads in a Google Sheets CRM.

[n8n - workflow](https://github.com/KaryneMiranda/n8n_BuscaDeImovelComIAIntegrada/blob/cbd28d435ec124e49ac60be7cd96463be17ed27e/Workflow_n8n%20-%20Hastag%20com%20IA.png)

## What it does

1. **Receives** new emails through a Gmail Trigger (checks every minute).
2. **Understands** the request with an AI Agent powered by Google Gemini.
3. **Looks up** available properties in a Google Sheets database (`buscar_imoveis` tool).
4. **Replies** to the customer in the same email thread, formatted in HTML.
5. **Registers or updates the lead** in a second Google Sheet (`registrar_lead` tool), using the sender's email to avoid duplicate rows.

The agent ("Ana") works for a fictional real estate agency and follows a detailed system prompt: tone of voice, company information, required documents, buying and renting process, FAQs and strict rules (for example, never invent properties and only register leads with real interest).

## Workflow nodes

| Node | Type | Role |
|---|---|---|
| Gmail Trigger | Trigger | Detects new incoming emails |
| AI Agent | LangChain Agent | Decides what to answer and which tools to use |
| Google Gemini Chat Model | Language model | Generates the reply |
| Simple Memory | Window buffer memory | Keeps conversation context (last 30 messages per thread) |
| buscar_imoveis | Google Sheets tool | Reads the property database |
| registrar_lead | Google Sheets tool | Appends or updates leads (matched by email) |
| Reply to a message | Gmail | Sends the answer in the same thread |

## Requirements

- [n8n](https://n8n.io) (self-hosted or cloud)
- A Google account with Gmail and Google Sheets access (OAuth2)
- A Google Gemini API key

## Setup

1. **Import the workflow**
   In n8n, go to *Workflows → Import from File* and select `workflow.json`.

2. **Create the credentials** in n8n and select them in each node:
   - Gmail OAuth2 (Gmail Trigger and Reply to a message)
   - Google Gemini (PaLM) API (Chat Model)
   - Google Sheets OAuth2 (both tools)

3. **Create the two spreadsheets** and select them in the Google Sheets nodes:

   **Properties sheet** (used by `buscar_imoveis`): one row per property, for example ID, type, neighborhood, bedrooms, price, purpose (sale/rent) and a "Pet Friendly" column.

   **Leads sheet** (used by `registrar_lead`) with these columns:

   `Data`, `Nome`, `E-mail`, `Telefone`, `Interesse (Compra/Aluguel)`, `Região de Preferência`, `Quartos`, `Orçamento Máximo (R$)`, `Imóvel de Interesse (ID)`, `Resumo da Conversa`, `Status`, `Próximo Passo`

4. **Adjust the system prompt** in the AI Agent node with your own company data (name, regions, prices, phone, website).

5. **Test and activate** the workflow.

## Customization ideas

- Filter the Gmail Trigger by label or sender so the agent only answers relevant emails.
- Add a human-approval step before sending replies.
- Send a notification (Slack, WhatsApp) when a new lead is registered.
- Connect the property sheet to a real CRM or database.

## Notes

- Credentials are **not** included in the exported JSON. Each user must create their own in n8n.
- The company, phone number and website in the prompt are examples. Replace them before using the workflow.
- Automatic replies to every incoming email can answer spam or personal messages, so add filters before running it on a real inbox.

## Tech stack

n8n · Google Gemini · Gmail API · Google Sheets API

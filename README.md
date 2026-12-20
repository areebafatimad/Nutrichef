# NutriChef AI

An AI-powered recipe, nutrition and exercise assistant built with **n8n**, the **Model Context Protocol (MCP)** and a web chat interface.

Users can chat in plain language to find recipes, check calories, calculate BMI, get exercise suggestions for the food they ate, and receive a summary by email. Every chat turn is saved to Google Sheets with its date and time.

> Course project by **Areeba Fatima**

---

## Features

- **Recipe finder**: search recipes by dish, ingredient, diet or maximum calories, with nutrition details (Spoonacular API)
- **Food to exercise**: tell the assistant what you ate and get total calories plus the minutes of walking, jogging, cycling and more needed to burn them (MET formula, with a built-in table of common foods including Pakistani dishes)
- **Calculator**: BMI, portions and totals, so the model never does maths in its head
- **Food knowledge**: short explanations of ingredients, dishes, vitamins and diets (Wikipedia)
- **Date and time**: so plans and logs use the right day
- **Chat log**: every message, reply and timestamp is saved to Google Sheets
- **Email summaries**: ask for a summary and it is sent through Gmail

---

## How it works

The project has two n8n workflows.

```
User / Web interface
        |
        v  POST (JSON)
 [ Webhook ] --> [ AI Agent (OpenAI) ] --> [ Respond to Webhook ]
                        |
                   [ MCP Client ]
                        |
                        v
            [ MCP Server Trigger ]  (workflow 1)
                        |
   calculator | wikipedia | date_time | recipe_search
   food to exercise | Google Sheets (read / append) | Gmail
```

1. **Nutrichef MCP Server** exposes all tools through an MCP Server Trigger node.
2. **Nutrichef client** receives the user's message on a webhook. An AI Agent decides which tools to call through the MCP Client node, then returns the answer.

---

## Tools (MCP server)

| Tool | Purpose | Source |
|---|---|---|
| `recipe_search` | Find recipes with nutrition info | Spoonacular API |
| `food to exercise` | Total calories and exercise minutes for foods eaten | n8n Code Tool |
| `calculator` | BMI, portions, totals | n8n Calculator |
| `wikipedia` | Food and nutrition facts | Wikipedia |
| `date_time` | Current date and day | n8n Date & Time |
| `Append row in sheet` | Save a chat record with its time and date | Google Sheets |
| `Get row(s) in sheet` | Read saved records | Google Sheets |
| `summary` | Email a summary | Gmail |

---

## Repository contents

| File | Description |
|---|---|
| `Nutrichef MCP Server.json` | n8n workflow that hosts all the tools |
| `Nutrichef client.json` | n8n workflow with the webhook, AI Agent and response |

---

## Setup

### Requirements
- An n8n account (n8n Cloud or self-hosted)
- A [Spoonacular](https://spoonacular.com/food-api) API key (free tier)
- An OpenAI API key (or another chat model)
- A Google account for Google Sheets and Gmail

### Steps

1. **Import the workflows.** In n8n choose *Workflows → Import from file* and import both JSON files.
2. **Add credentials** in n8n: Google Sheets OAuth2, Gmail OAuth2 and OpenAI.
3. **Add your Spoonacular key.** In the `recipe_search` node, replace the key in the URL with your own. It is better to store it as an n8n credential than to type it into the URL.
4. **Connect your sheets.** In both Google Sheets nodes, select your own spreadsheet. The chat log sheet needs the columns `user message`, `AI response` and `time and date stamp`.
5. **Set the email address.** In the `summary` Gmail node, set the recipient (or let the model fill it).
6. **Activate the MCP server workflow** and copy the **Production URL** of the MCP Server Trigger.
7. **Update the client workflow.** Paste that URL into the `MCP Client` node, then activate the workflow.
8. **Copy the Webhook Production URL** from the client workflow. This is the address your chat interface sends messages to.

### Request format

```http
POST <your-webhook-url>
Content-Type: application/json

{
  "chatInput": "Today I ate biryani and 2 rotis. I weigh 62 kg.",
  "sessionId": "user-123"
}
```

---

## Example questions

- "Suggest a high protein dinner under 500 calories using chicken and spinach."
- "Today I ate biryani and 2 rotis. I weigh 62 kg. Which exercise should I do?"
- "I weigh 62 kg and I am 165 cm tall. What is my BMI?"
- "What is vitamin B12 and which foods contain it?"
- "Send me a summary of this chat."

---

## Safety and limits

- The assistant gives **general information, not medical advice**. For allergies, medical conditions or weight-loss targets it points users to a doctor or dietitian.
- Nutrition and exercise values are **estimates**.
- The agent is told never to invent nutrition values and to use tools first.
- Free API tiers have request limits.

---

## Security notes

- Never commit API keys, tokens or private webhook URLs to a public repository. Use n8n credentials and keep secrets out of exported workflow files.
- Protect the public webhook with header authentication and restrict allowed origins before sharing it widely.

---

## Built with

n8n, Model Context Protocol (MCP), OpenAI, Spoonacular API, Wikipedia, Google Sheets, Gmail

## Future improvements

- Web chat interface (HTML, CSS and JavaScript)
- Barcode lookup with Open Food Facts
- Food photo analysis with a vision model
- Weekly meal planner
- Urdu and English support
- Grocery lists and allergy profiles

## Author

**Areeba Fatima**

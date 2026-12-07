# Logistify for Unleashed: ChatGPT plugin for Unleashed Software

**Logistify for Unleashed is a plugin for ChatGPT, Claude, Microsoft 365 Copilot, Gemini and Perplexity. It lets the assistant read customers, products, sales orders, suppliers, purchase orders and warehouses in an Unleashed account connected to Logistify and, with your permission, create new sales orders and push them to Unleashed, and import Unleashed customers, products and sales orders into Logistify. OpenAI approved it for ChatGPT's plugin directory on November 10, 2026.**

This repository holds documentation only: how to install and use the plugin. It's maintained by [Logistify AI](https://logistify.ai/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme). Last checked December 7, 2026.

![OpenAI's email approving the Logistify for Unleashed plugin](assets/openai-approval-email-unleashed.webp)

## Contents

- [Install it in ChatGPT](#install-it-in-chatgpt)
- [Add it by its MCP server address](#add-it-by-its-mcp-server-address)
- [What you need](#what-you-need)
- [What it can read and change](#what-it-can-read-and-change)
- [All 16 tools](#all-16-tools)
- [Questions to try](#questions-to-try)
- [Other assistants](#other-assistants)
- [Data, disconnecting and limits](#data-disconnecting-and-limits)
- [FAQ](#faq)

## Install it in ChatGPT

The plugin is listed in ChatGPT's plugin directory as **Logistify for Unleashed**, by Logistify AI. OpenAI's help says the directory is available on every ChatGPT plan, on web, desktop and mobile (checked November 13, 2026). Whether you can install a given plugin depends on your plan, workspace, role and region. In a Business or Enterprise workspace, an admin can choose which plugins members may install.

1. In ChatGPT, open **Plugins** in the side menu, or select **Plugins** under the message box.
2. In the **Search plugins** box, type `Unleashed` and select **Logistify for Unleashed**, by Logistify AI.
3. Select **Install plugin**, then sign in with your Logistify login and choose your company.
4. On Logistify's connect page, tick **Allow changes** only if ChatGPT should be able to make the changes listed below. Left unticked, ChatGPT can read but can't change anything.

![ChatGPT with Plugins highlighted in the side menu and under the message box](assets/chatgpt-plugins-menu.webp)

![ChatGPT's Plugins page with the Search plugins box highlighted](assets/chatgpt-plugins-search.webp)

![ChatGPT plugin search results for Unleashed, with Logistify for Unleashed by Logistify AI highlighted](assets/chatgpt-search-unleashed.webp)

![The Logistify for Unleashed plugin page in ChatGPT with the Install plugin button highlighted](assets/chatgpt-install-unleashed.webp)

## Add it by its MCP server address

A workspace admin can also add the plugin as a custom MCP server at:

```
https://mcp.logistify.ai/unleashed/mcp
```

OpenAI's help says custom MCP servers are for ChatGPT Business and Enterprise/Edu workspaces on ChatGPT web, and that on Business only admins and owners can add and publish them (checked November 3, 2026).

1. In ChatGPT, open **Plugins**, select the plus button, then **Add custom MCP server**.
2. Name it `Logistify for Unleashed`, enter the address above, and choose **OAuth** for authentication.
3. Accept the warning, select **Create as a plugin**, and review the tools ChatGPT finds.
4. An admin or owner publishes it for the workspace. Members then sign in with their Logistify login the first time they use it.

## What you need

- A Logistify account with your Unleashed account already connected to Logistify. Unleashed is cloud software, so there's no Windows computer to keep on.
- A plan that includes the plugin: **Starter is $99 a month per company**, and the plugin is included at no extra cost in Logistify's Core, Business and Enterprise plans. There's no free trial.
- To get set up, [talk to Logistify](https://logistify.ai/get-started/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme).

## What it can read and change

**It can read** customers, products, sales orders, suppliers, purchase orders and warehouses in Unleashed, plus Logistify's own sales orders and push results.

**It can make five changes**, the same ones Logistify's own screens make, and only these:

1. Create a new sales order from your chat request and push it to Unleashed.
2. Push sales orders already saved in Logistify to Unleashed as new sales orders.
3. Import Unleashed customers into Logistify.
4. Import Unleashed products into Logistify.
5. Import Unleashed sales orders into Logistify.

Changes happen only when the connection has **Allow changes** ticked, and before each one the assistant tells you exactly what will happen and waits for a clear yes. Changes are queued, so the assistant checks the push or import result before telling you it's done.

It can't change any other record in Unleashed: no customers, products, purchase orders, stock or suppliers, and no edits or deletes.

## All 16 tools

11 read and 5 make changes. The tool names are as ChatGPT and Claude show them.

| Tool | Reads or changes | What it reads or changes |
|---|---|---|
| Find Unleashed customers | Reads | Customers, by text in the customer code or name |
| Import Unleashed customers into Logistify | **Changes** | Unleashed customers, brought into Logistify |
| Find Unleashed products | Reads | Products, by product code or description |
| Import Unleashed products into Logistify | **Changes** | Unleashed products, brought into Logistify |
| List Unleashed sales orders | Reads | A customer's sales orders, or one order by number |
| Find sales orders in Logistify | Reads | Sales orders saved in Logistify |
| Create a sales order and push it to Unleashed | **Changes** | A new sales order you ask for in chat, created in Logistify and pushed to Unleashed |
| Push sales orders to Unleashed | **Changes** | Orders saved in Logistify, created in Unleashed as new sales orders |
| Check Unleashed push results | Reads | The result of a push, so the assistant can tell when an order is in Unleashed |
| Import Unleashed sales orders into Logistify | **Changes** | Unleashed sales orders, brought into Logistify |
| Find Unleashed suppliers | Reads | Suppliers, by browsing or by the start of the supplier code (Unleashed can't search suppliers by name) |
| List Unleashed purchase orders | Reads | A supplier's purchase orders, or one by number |
| List Unleashed warehouses | Reads | The warehouses in the Unleashed account |
| Check what is already in Logistify | Reads | Whether records are already in Logistify |
| List Unleashed connections | Reads | The company's Unleashed connections in Logistify |
| Show the connected Logistify account | Reads | The Logistify account and company the connection uses |

Good to know:

- For a new sales order, the customer and products must already be linked to Unleashed (import them first if they aren't) and are matched by exact code. A line with no price anywhere is refused, and a retry doesn't create a second order.
- Orders already in Unleashed are left out of a push, and an order with no customer is refused.
- Results come one page at a time, so a page isn't the full list or a company total.

## Questions to try

- Find our customer Harbor Supply in Unleashed and show their latest sales orders.
- Create an order for Harbor Supply: 12 of product BRK-200, delivered next Friday.
- Push the sales orders waiting in Logistify to Unleashed, then check the result.
- Import our Unleashed customers and products into Logistify.
- Show our open purchase orders with a supplier whose code starts with HAR.
- Which warehouses do we have in Unleashed?

(Customer, product and supplier names are examples.)

## Other assistants

The same plugin works in ChatGPT, Claude, Microsoft 365 Copilot (a package Logistify sends and your Microsoft 365 admin deploys), Gemini (the consumer Gemini app) and Perplexity. Each adds it differently. Setup pages:

- [ChatGPT](https://logistify.ai/plugins/unleashed/chatgpt/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme)
- [Claude](https://logistify.ai/plugins/unleashed/claude/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme), and its [GitHub docs](https://github.com/logistify-ai/logistify-unleashed-claude-connector)
- [Microsoft 365 Copilot](https://logistify.ai/plugins/unleashed/microsoft-copilot/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme)
- [Gemini](https://logistify.ai/plugins/unleashed/gemini/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme)
- [Perplexity](https://logistify.ai/plugins/unleashed/perplexity/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme)

The plugin is listed in ChatGPT's plugin directory. In the other assistants it isn't listed yet, so it's added as each setup page shows.

## Data, disconnecting and limits

- What the assistant reads is sent to its maker (OpenAI, Anthropic, Microsoft, Google or Perplexity). Each connection covers one company.
- To disconnect, open the company in Logistify and press **Disconnect** under Settings, then ChatGPT and Claude, then Connected assistants, or remove the plugin in ChatGPT's settings. Removal takes effect on the next request.
- What Logistify keeps, and for how long, is in the [privacy policy](https://logistify.ai/privacy/). See also the [terms](https://logistify.ai/terms/) and [support](https://logistify.ai/support/).

## FAQ

**Is there a ChatGPT plugin for Unleashed?** Yes. Logistify for Unleashed is in ChatGPT's plugin directory: open Plugins in the side menu, search for Unleashed and select Install plugin.

**Does Unleashed make its own ChatGPT or Claude app?** We found no app made by Unleashed itself. On October 23, 2026, Claude's, Google Workspace's, Microsoft's and Amazon Quick's public directories didn't list Unleashed, and ChatGPT's public plugin pages didn't name an Unleashed-made app. Unleashed's own assistant, Evo Copilot, works inside Unleashed, not from outside assistants.

**Does it work with Claude?** Yes, as a custom connector. See the [Claude setup page](https://logistify.ai/plugins/unleashed/claude/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme) or the [Claude connector docs on GitHub](https://github.com/logistify-ai/logistify-unleashed-claude-connector).

**Can it create a sales order in Unleashed?** Yes, with Allow changes ticked and your yes. The assistant reads the whole order back first, then Logistify creates it and pushes it to Unleashed.

## Related

- [Logistify for Unleashed plugin page](https://logistify.ai/plugins/unleashed/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme)
- [Can ChatGPT, Claude, Gemini or Copilot connect to Unleashed?](https://logistify.ai/guides/unleashed/use-chatgpt-claude-with-unleashed/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-plugin-readme)
- [Logistify for Unleashed (Claude connector for Unleashed)](https://github.com/logistify-ai/logistify-unleashed-claude-connector)
- [Logistify QuickBooks Desktop (ChatGPT plugin for QuickBooks Desktop)](https://github.com/logistify-ai/logistify-quickbooks-desktop-chatgpt-plugin)

---

ChatGPT and OpenAI are trademarks of OpenAI. Unleashed is a trademark of its owner. Logistify AI is an independent company and isn't affiliated with or endorsed by OpenAI or Unleashed; OpenAI reviewed and approved this plugin for its plugin directory.

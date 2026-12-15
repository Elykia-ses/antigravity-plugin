# Elykia

Elykia is marketing attribution and ecommerce analytics for online stores. This plugin connects Antigravity to your Elykia account, so the agent can answer questions with your real sales, campaign and channel numbers.

## What it can do
- **Read** the data of the Elykia profiles you have access to: KPIs (revenue, ad spend, MER, orders, margin), attribution by channel, campaign and ad under each model, customer journeys and funnel, products sold and recent orders, discounts, cart recovery and website metrics.
- **Update your Elykia cost settings** when you ask: product costs, VAT, commissions, shipping and fixed costs. Every change shows a preview first and is saved only after you confirm. It changes Elykia's calculations only.

It does **not** create or edit ad campaigns or budgets, change your store's catalog or prices, or make purchases.

## Requirements
- An Elykia account with an active subscription and at least one connected profile. Sign up at https://www.elykia.com.ar.

## Sign-in
The plugin connects to `https://www.elykia.com.ar/api/mcp` (Streamable HTTP) with OAuth 2.1 (PKCE and dynamic client registration). No API key or configuration is needed:

1. Open **Plugins** (Customizations) › **Installed** › **MCP Servers** and hit **Authenticate** next to Elykia.
2. Sign in to Elykia in your browser and approve the access.
3. Paste the authorization code into Antigravity and hit **Submit**.

The agent sees exactly the profiles you see in Elykia. You can revoke its access at any time from Elykia (**Connect › AI assistants**).

## Example prompts
- "Summarize my store's performance over the last 30 days."
- "Compare how each attribution model credits revenue to my channels."
- "Show my campaign performance for the last 30 days under linear attribution."
- "Which products sold the most this month?"
- "Set the unit cost for SKU ABC-123 to USD 16 starting next month." (preview first, then confirm)

## Links
- Website: https://www.elykia.com.ar
- Support: https://www.elykia.com.ar/support
- Privacy policy: https://www.elykia.com.ar/privacy
- Terms of service: https://www.elykia.com.ar/terms

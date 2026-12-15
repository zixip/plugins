<p align="center">
  <a href="https://zixip.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
      <img src="assets/logo.svg" alt="Zixip" height="48">
    </picture>
  </a>
</p>

<p align="center">Build and run a small business's website from your AI app.</p>

<p align="center">
  <a href="https://zixip.com/claude/">Claude</a> ·
  <a href="https://zixip.com/chatgpt/">ChatGPT</a> ·
  <a href="https://zixip.com/claude-code/">Claude Code</a> ·
  <a href="https://zixip.com/cursor/">Cursor</a> ·
  <a href="https://zixip.com/mcp/">Any MCP app</a>
</p>

# Zixip for AI apps

[Zixip](https://zixip.com) hosts the
site and everything around it: forms that drop leads into a CRM, short links and QR codes,
link-in-bio pages and menus, email to contacts, and a shop whose orders reach the seller on
WhatsApp, by text, by email or at their own checkout.

This repository is the Zixip plugin: the remote MCP server (`https://app.zixip.com/api/mcp`) plus
three skills (`zixip-links`, `zixip-crm`, `zixip-shop`). It works on every Zixip plan, Free
included. There's no API key: the first time a tool runs, Zixip opens in your browser; sign in,
pick a workspace and read-and-change or read-only access, and select Allow.

## Claude Code

```bash
claude plugin marketplace add zixip/plugins
claude plugin install zixip@zixip
```

Then start `claude`, type `/mcp`, pick `zixip` and sign in. Only want the server?
`claude mcp add --transport http zixip https://app.zixip.com/api/mcp`

## Cursor and Grok

Add the plugin from the marketplace, or add the server yourself in Cursor's `mcp.json`:

```json
{ "mcpServers": { "zixip": { "url": "https://app.zixip.com/api/mcp" } } }
```

## The skills alone

```bash
npx skills add zixip/plugins
```

## Claude, ChatGPT and other apps

- **Claude:** add Zixip from the [connector directory](https://claude.ai/directory/connectors/zixip).
- **ChatGPT:** [step by step](https://zixip.com/chatgpt/).
- **Any app that takes an MCP server address:** [zixip.com/mcp](https://zixip.com/mcp/).

## What it can do

Hosted websites with forms, short links and QR codes, names on zixip.to, link-in-bio pages, digital
cards, menus and forms, custom domains, contacts, follow-ups and deals, email to contacts, products,
stock and orders, webhooks, and stats. The app only works in the workspace you connected, with what
your role there allows, and asks before it sends an email, deletes anything or changes where a
printed QR code goes. Disconnect it any time in Zixip under Integrations, AI apps and API keys.

## Plans and upgrade links in results

Zixip is a paid product with a Free plan, and some results mention Zixip's own paid plans and
add-ons, never anyone else's:

- `whoami` returns the workspace's plan, what is left of it, the next plan up with its price and
  an `upgrade_url`, plus the add-ons for sale with a `buy_url` each on paid plans.
- A call that reaches a plan limit says which plan raises it; `list_sites` shows a Free site's
  monthly views and limit, and `deploy_site` says when a site stays a private preview until the
  workspace upgrades.
- The skills tell the AI to offer `upgrade_url` or a `buy_url` only when the person wants more
  room or reaches a limit.

These links lead only to Zixip's own billing page for the connected workspace. Results carry no
ads, affiliate links or offers from anyone else.

## Links

- [Support](https://zixip.com/support/) · support@zixip.com
- [Privacy](https://zixip.com/legal/privacy/) · [Terms](https://zixip.com/legal/terms/)

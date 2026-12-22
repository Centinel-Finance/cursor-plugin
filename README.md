# Centinel for Cursor

Connects Cursor to [Centinel](https://www.centinel.finance), an accounting operations platform, through its remote MCP server.

## What it does

- **Invoices**: search, count and total supplier invoices, open one, find duplicates.
- **Ledger audit**: list findings, see why an entry was flagged, search journal lines.
- **Coding rules**: find, read, create and update the rules that code invoice lines.
- **Workflows**: draft, run and publish accounting workflows and read their runs.

## Set up

You need a Centinel account.

1. In Centinel, open **Settings → AI clients (MCP)** and switch MCP on for your workspace.
2. Install this plugin. Cursor opens Centinel in your browser.
3. Sign in, pick the workspaces to share and select **Allow access**.

There is no API key to configure. The connection acts as you, with your permissions, and you can disconnect it in **Settings → AI clients (MCP)**.

Some tools change data in Centinel, and a published workflow can write to your connected ERP. Review what Cursor is about to run before you approve it.

## Help

- Guide: https://os.centinel.finance/docs/mcp
- Support: support@centinel.finance
- Privacy: https://www.centinel.finance/privacy
- Terms: https://www.centinel.finance/terms

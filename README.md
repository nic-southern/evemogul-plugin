# EVE Mogul for Claude, Cursor and Grok

Connect your assistant to your EVE Mogul account and ask about your EVE Online
trading: how the month went, which orders are undercut, what stock is not
selling, and how your net worth has changed. It can also check market prices,
estimate build costs, plan industry projects, and keep your shopping lists.

One set of skills serves every assistant.

EVE Mogul is an unofficial tool made by [nic-southern](https://github.com/nic-southern).
CCP Games, who make EVE Online, don't run or endorse it. "EVE" and "EVE Online"
are CCP's trademarks.

You need an EVE Mogul trial or paid plan. The industry planner needs a Mogul
plan with industry access.

## Install in Claude

On claude.ai, in the desktop app, or in Cowork:

1. Open **Customize**, then **Plugins**, then **Add**, then **Add marketplace**.
2. Enter `https://github.com/nic-southern/evemogul-plugin` and install
   **EVE Mogul (Unofficial)**.
3. On the plugin's **Connectors** tab, connect **evemogul**. Sign in to EVE Mogul
   and choose **Allow access**.

In Claude Code:

```
/plugin marketplace add nic-southern/evemogul-plugin
/plugin install eve-mogul@evemogul
```

Then run `/mcp` and sign in to **evemogul**.

## Install in Cursor or Grok

1. Install **EVE Mogul** from the Cursor Marketplace. Grok uses the same listing.
2. When asked, sign in to EVE Mogul and choose **Allow access**.
3. Confirm the connection appears under Installed.

## What you can ask

- "How did my trading go this month compared with last month?"
- "Which of my sell orders are undercut, and what should I change them to?"
- "Which character has free order slots, and who pays the lowest fees?"
- "What stock have I had for over 60 days?"
- "Profit by station for the last quarter"
- "What is my best margin item with more than 1B in sales?"
- "How has my net worth changed since October?"
- "Is it cheaper to build this than buy it in Jita?"
- "Plan two Revelations and an Apostle, and save what I need to buy as a list"
- "Match my running jobs with my projects. What can I start now?"

## Data

The plugin runs nothing on your computer. Your assistant sends the details of
each question, such as dates and item names, to `www.evemogul.com`, and gets back
data from the EVE Mogul account you signed in with. That can include characters,
wallet balances, trades and profit, market orders, contracts, assets, skills,
and industry jobs. What comes back becomes part of your conversation, under your
assistant's own privacy terms.

It can change your shopping lists and industry planner projects. It can't change
anything else on EVE Mogul, and it can't do anything in the game. You can disconnect it at any time from your
EVE Mogul user settings.

See the [Privacy Policy](https://www.evemogul.com/privacy) and
[Terms of Service](https://www.evemogul.com/terms).

## Test locally

Claude Code can load this folder without installing it:

```bash
claude plugin validate .
claude --plugin-dir .
```

For Cursor Desktop:

```bash
ln -s "$(pwd)" ~/.cursor/plugins/local/eve-mogul
```

Then run **Developer: Reload Window**, open **Customize**, and confirm the
**EVE Mogul** skills plus the `evemogul` server. On Teams or Enterprise, an admin
must enable **Allow Local Plugin Imports**. A marketplace install with the same
`name` wins over this local copy.

`.mcp.json` (Claude) and `mcp.json` (Cursor) both point at production
(`https://www.evemogul.com/api/mcp`). To try a local app instead, temporarily set
the URL to `http://127.0.0.1:3000/api/mcp`.

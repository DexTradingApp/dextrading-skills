# DexTrading: copy trading, smart-money and narratives skills for AI agents

Official DexTrading repository for AI agents and developers. DexTrading (https://dextrading.com) is an on-chain
analytics and copy trading platform for DEX traders, live on **BNB Smart Chain (BSC, chain ID 56)**, Solana, Base and
Robinhood Chain, with wallet rankings and smart-money data also on Ethereum, Arbitrum and Optimism.

This repository holds:

- [`skills/dextrading-copy-trading/SKILL.md`](skills/dextrading-copy-trading/SKILL.md): an Agent Skill for
  group copy trading on Solana, BNB Chain, Base and Robinhood Chain: build a copy group that buys only when several
  proven wallets agree, find traders worth copying, check or compare wallets and see what smart money is buying;
- [`skills/dextrading-perps-copy-trading/SKILL.md`](skills/dextrading-perps-copy-trading/SKILL.md): an Agent Skill for
  copying Hyperliquid and Aster futures traders, one trader or a copy group, with your own AI agent;
- [`skills/dextrading-solana-narratives/SKILL.md`](skills/dextrading-solana-narratives/SKILL.md): an Agent Skill for
  Solana meme coin narratives, the Solana trenches (new coins from the last 24 hours) and the story behind any coin:
  its narrative, why it trends with the news source, the coins named like it and the proven wallets that bought it;
- [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json): the Claude plugin (the three skills plus the DexTrading
  MCP server); [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json): the same for Cursor;
- [`.antigravity-plugin/plugin.json`](.antigravity-plugin/plugin.json): the same plugin for Google Antigravity (with
  [`mcp_config.json`](mcp_config.json) and [`assets/logo.svg`](assets/logo.svg));
  [`gemini-extension.json`](gemini-extension.json): the Gemini CLI extension (the MCP server; the three skills load from
  `skills/`);
- [`mcp.json`](mcp.json): the client config for DexTrading's free, read-only remote MCP server;
- [`bnbconfig.json`](bnbconfig.json): BNB Smart Chain network settings (chain ID 56, RPC, explorer) and DexTrading's BNB
  Chain pages;
- [`examples/bnb-chain-smart-money.md`](examples/bnb-chain-smart-money.md): a runnable example (save its code as a `.mjs`
  file) that checks the RPC is BNB Smart Chain, asks DexTrading what proven wallets are buying on BSC, and reads each
  top buyer's BNB balance.

## Quick start

### MCP server (no key, no sign-in)

```
https://dextrading.com/api/mcp
```

Claude Code:

```bash
claude mcp add --transport http dextrading https://dextrading.com/api/mcp
```

Gemini CLI (the MCP server and the three skills):

```bash
gemini extensions install https://github.com/DexTradingApp/dextrading-skills
```

Cursor, VS Code and other clients: copy [`mcp.json`](mcp.json). Set-up for each client: https://dextrading.com/mcp

### Agent Skill

```bash
npx skills add DexTradingApp/dextrading-skills
```

or copy a folder from `skills/` (such as `skills/dextrading-copy-trading/`) into your agent's skills folder.

### BNB Chain example

Node 18 or newer, no dependencies. Save the code in [`examples/bnb-chain-smart-money.md`](examples/bnb-chain-smart-money.md)
as `examples/bnb-chain-smart-money.mjs`, then:

```bash
node examples/bnb-chain-smart-money.mjs 5
```

## MCP tools

| Tool | What it answers | Chains |
|---|---|---|
| `find_traders_to_copy` | The best traders to copy now, each with a report card and a copy link | solana, bsc, base, robinhood |
| `trader_report_card` | One wallet's rankings, profit, win rate, hold time, red flags and verdict | solana, eth, bsc, base, arbitrum, optimism, robinhood |
| `compare_traders` | 2 to 5 wallets side by side and the coins they bought in common | same as above |
| `build_copy_squad` | A group of traders copied as one, buying only when several agree | solana, bsc, base, robinhood |
| `smart_money_buying_now` | The coins proven wallets are buying now, with dollars in and out and top buyers | solana, eth, bsc, base, arbitrum, optimism, robinhood |
| `narratives_now` | The meme coin narratives leading a chain now, why each coin trends, and the narratives that started in the last 24 hours | solana, bsc, base, eth, robinhood |
| `narrative_traders_to_copy` | The proven wallets buying one narrative's coins, each with a copy link, and a copy group of them | solana, bsc, base, robinhood |

All tools are read-only. Copy links open DexTrading's copy form filled in; nothing trades until the user confirms there
and funds a copy wallet.

## Technology stack

- **Blockchains**: BNB Smart Chain (chain ID 56), Solana, Base, Robinhood Chain, Ethereum, Arbitrum, Optimism
- **Agent interface**: Model Context Protocol (Streamable HTTP, JSON-RPC 2.0), Agent Skills (`SKILL.md`)
- **Web app**: Next.js, wagmi / viem for EVM wallets (BNB Smart Chain included)

## Supported networks

| Network | Chain ID | DexTrading features |
|---|---|---|
| **BNB Smart Chain Mainnet** | 56 | Copy trading, copy squads, trader rankings, smart-money buys, token and wallet pages |
| Solana | n/a | Copy trading, strategies, rankings, smart-money buys, swaps, prediction markets |
| Base | 8453 | Copy trading, rankings, smart-money buys |
| Robinhood Chain | n/a | Copy trading, rankings, smart-money buys |
| Ethereum | 1 | Rankings, smart-money buys, token and wallet pages |
| Arbitrum One | 42161 | Rankings, smart-money buys |
| Optimism | 10 | Rankings, smart-money buys |

## Contract addresses

DexTrading has no cryptocurrency token. On BNB Smart Chain it has no contract of its own: copied trades are swaps made by
each account's own copy wallet. Its one contract is the DexTrading Pro pass NFT on Base:
`0x26438dd6e307610033a0e5c744de20b74be5b25e`.

## Features

- **Copy trading on BNB Chain**: a copy wallet buys and sells when a chosen trader's wallet does, or when 2 or more
  wallets of a chosen group agree; 2% fee per copied trade, no subscription. https://dextrading.com/copy-trade
- **Smart-money tracking**: wallets ranked by profit that holds up after unsold coins, win rate and hold time, with
  launchers, fake numbers and inactive wallets left out.
- **Token and wallet pages** for every BNB Chain token and wallet DexTrading tracks:
  `https://dextrading.com/tokens/bsc/<token>` and `https://dextrading.com/wallet/<wallet>/bsc`.
- **Narratives on BNB Chain**: which market themes are moving and who is buying them. https://dextrading.com/narratives/bsc
- **Telegram**: copy trading as a Telegram mini app from [@Dextradingwalletbot](https://t.me/Dextradingwalletbot).
- 22 languages.

## What the plugin runs, sends and fetches

- The plugin runs no scripts and installs nothing: the skills are instructions only. `examples/` holds one optional
  example for developers, as a Markdown page (read-only calls to the MCP server and a public BNB Chain RPC); the plugin
  never runs it.
- It connects one remote MCP server, `https://dextrading.com/api/mcp` (read-only, no sign-in, no key). Tool calls send
  only the arguments shown in the skills (a chain name, a period, a trading style, a narrative's name, wallet addresses the
  user gives).
- The Hyperliquid and Aster skill reads DexTrading's public pages https://dextrading.com/copy-trade/hyperliquid,
  https://dextrading.com/copy-trade/aster and https://dextrading.com/llms.txt with the client's own web fetch.
- The narratives skill calls the MCP server's `narratives_now` and `narrative_traders_to_copy` when it is connected,
  and otherwise reads DexTrading's public pages https://dextrading.com/llms.txt,
  https://dextrading.com/narratives/solana (and the other networks' and themes' narratives pages),
  https://dextrading.com/hot-narratives/solana, https://dextrading.com/trenches and a coin's page
  https://dextrading.com/tokens/solana/{contract address} with the client's own web fetch, with the filters in the
  skill; it sends nothing else.
- Nothing trades, signs or moves money. Copy links open DexTrading's copy form; nothing happens until the user confirms
  there. Privacy policy: https://dextrading.com/privacy-policy

## Links

- Website: https://dextrading.com
- MCP set-up: https://dextrading.com/mcp
- X: https://x.com/dextradingapp
- Telegram: https://t.me/dextrading

Data are past results, not financial advice. Copied trades can lose money.

Not personal investment advice: answers are the same for every user and made without knowing anyone's finances, goals
or risk. DexTrading is not paid to promote any coin or trader and holds no positions in what it covers.

## License

MIT

# DexTrading

DexTrading (https://dextrading.com) ranks on-chain traders from its own tracking of the wallets it follows and lets
people copy them, one wallet or a copy group that buys a coin only when several proven wallets agree. This plugin gives
your agent DexTrading's free, read-only MCP server and three skills, so it can answer who is worth copying, what a wallet
is really like, what proven wallets are buying and which meme coin narratives lead a chain right now.

## What it adds

- **MCP server `dextrading`**: https://dextrading.com/api/mcp (remote, Streamable HTTP). No key, no sign-in, nothing to
  set up. Seven read-only tools:

  | Tool | What it answers |
  |---|---|
  | `find_traders_to_copy` | The traders worth copying now on a chain, each with a report card and a copy link |
  | `trader_report_card` | One wallet's rankings, profit, win rate, hold time, red flags and verdict |
  | `compare_traders` | 2 to 5 wallets side by side and the coins they bought in common |
  | `build_copy_squad` | A group of traders copied as one, buying only when several agree |
  | `smart_money_buying_now` | The coins proven wallets are buying now, with dollars in and out and top buyers |
  | `narratives_now` | The meme coin narratives leading a chain now and the ones that started in the last 24 hours |
  | `narrative_traders_to_copy` | The proven wallets buying one narrative's coins, each with a copy link |

- **Skills**: `dextrading-copy-trading` (Solana, BNB Chain, Base and Robinhood Chain), `dextrading-perps-copy-trading`
  (Hyperliquid and Aster futures traders) and `dextrading-solana-narratives` (narratives, the trenches and the story
  behind any coin).

Copy trading runs on Solana, BNB Chain, Base and Robinhood Chain; rankings and smart-money buys also cover Ethereum,
Arbitrum and Optimism.

## Try it

- "Which Solana traders are worth copying right now, and why?"
- "Give me a report card for wallet <address> on Solana."
- "Which meme coin narratives lead Solana right now, and which proven wallets are buying them?"

## What it runs and sends

The plugin runs no scripts and installs nothing: the skills are instructions only. Tool calls send only a chain name, a
period, a trading style, a narrative's name or wallet addresses you give. Nothing trades, signs or moves money: copy
links open DexTrading's copy form, and nothing happens until you confirm there.

## Links

- Set-up and documentation: https://dextrading.com/mcp
- Website: https://dextrading.com
- Support: https://dextrading.com/contact
- Privacy policy: https://dextrading.com/privacy-policy
- Terms of use: https://dextrading.com/terms-of-use

All figures are past results. Not personal investment advice: answers are the same for every user and made without
knowing anyone's finances, goals or risk. Copied trades can lose money.

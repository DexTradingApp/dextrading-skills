# DexTrading for Claude

DexTrading (https://dextrading.com) ranks on-chain traders from its own tracking of the wallets it follows and lets
people copy them, one wallet or a copy group that buys a coin only when several proven wallets agree. This plugin gives
Claude DexTrading's free, read-only connector and three skills, so it can answer who is worth copying, what a wallet is
really like, what proven wallets are buying and which meme coin narratives lead a chain right now.

This branch holds the Claude plugin only. Everything else, with set-up for other assistants, is on the
[main branch](https://github.com/DexTradingApp/dextrading-skills).

## What it adds

- **Group copy trading** on Solana, BNB Chain, Base and Robinhood Chain: build a copy group of proven wallets, find
  traders worth copying, get any wallet's report card, compare wallets and see what proven wallets are buying.
- **Hyperliquid and Aster copy trading**: how copying one futures trader or a group works, what it costs, and the most
  profitable traders right now, read from DexTrading's live pages.
- **Solana narratives, trenches and coin stories**: which narratives lead now and why, the new coins of the last 24
  hours, and the story behind any coin.

The connector has seven tools. All of them only read:

| Tool | What it answers |
|---|---|
| `find_traders_to_copy` | The traders worth copying now on a chain, each with a report card |
| `trader_report_card` | One wallet's rankings, profit, win rate, hold time, red flags and verdict |
| `compare_traders` | 2 to 5 wallets side by side and the coins they bought in common |
| `build_copy_squad` | A group of traders copied as one, buying only when several agree |
| `smart_money_buying_now` | The coins proven wallets are buying now, with dollars in and out |
| `narratives_now` | The meme coin narratives leading a chain now and the ones that started in the last 24 hours |
| `narrative_traders_to_copy` | The proven wallets buying one narrative's coins |

## What to ask

- "Which Solana traders are worth copying right now, and why?"
- "Give me a report card for this Solana wallet."
- "Build me a copy group that buys only when several traders agree."
- "Which meme coin narratives lead Solana right now, and which proven wallets are buying them?"

## What it runs and sends

The plugin runs no scripts and installs nothing: the skills are written instructions only. Tool calls send only a chain
name, a period, a trading style, a narrative's name or the wallet addresses you give. The Hyperliquid and Aster skill and
the narratives skill also read DexTrading's public pages with Claude's own web fetch. No account is needed. Nothing
trades, signs or moves money: copy links open DexTrading's copy form, and nothing happens until you confirm there and
fund a copy wallet yourself. Each copied coin trade then costs 2%.

## Links

- Set-up and documentation: https://dextrading.com/mcp
- Website: https://dextrading.com
- Support: https://dextrading.com/contact
- Privacy policy: https://dextrading.com/privacy-policy
- Terms of use: https://dextrading.com/terms-of-use

All figures are past results. Not personal investment advice: answers are the same for every user and made without
knowing anyone's finances, goals or risk. DexTrading is not paid to promote any coin or trader and holds no positions in
what it covers. Copied trades can lose money.

## License

MIT

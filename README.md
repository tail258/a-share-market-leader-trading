# A-Share Market Leader Trading

A simple Codex skill for identifying and analyzing market-leading stocks in China's A-share market.

## Install

Clone this repository into your personal Codex skills directory:

```powershell
git clone https://github.com/tail258/a-share-market-leader-trading.git "$env:USERPROFILE\.agents\skills\a-share-market-leader-trading"
```

## Files

- `SKILL.md` — installable skill definition.
- `TESTS.md` — acceptance scenarios and static pass criteria.

## Intended use

Start a chat, invoke the skill (or ask for portfolio/trading analysis), then upload a complete brokerage holdings screenshot. The skill will parse the portfolio, research fresh market conditions, inspect T-2/T-1 hot sectors and leaders, evaluate short-term emotion, and return a fixed 9-part trading decision card.

This workflow aims to improve decision quality; it cannot guarantee profit or a fixed monthly return.

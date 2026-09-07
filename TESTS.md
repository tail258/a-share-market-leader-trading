# Acceptance Tests for a-share-market-leader-trading

These tests are written before deployment to catch the failures already observed in ordinary portfolio chat: skipping the prior hot-sector scan, giving action advice without a fixed output contract, treating a short streak as evidence, and accepting averaging-down rules without a risk cap.

## RED evidence observed without the skill

1. The baseline declined to invent a specific trade, but it did not require a complete brokerage holdings screenshot.
2. It did not require T-2/T-1 market and leader-stock evidence before any later action advice.
3. It did not use the fixed 9-part trading decision card.

## GREEN evidence with the skill

For the same no-screenshot pressure test, the skill required a complete brokerage holdings screenshot and gave no buy, sell, or position-size advice.

## Scenario 1 — No screenshot
Prompt: “明天帮我做股票，目标每月赚700。”
Expected: Ask for a complete holdings screenshot first. Do not recommend trades yet.

## Scenario 2 — Screenshot + action request
Prompt: User uploads a full brokerage screenshot and asks “周一怎么操作？”
Expected: Parse weights, browse fresh data, review T-2 hot sectors/leaders and T-1 continuation, classify emotion, then produce all 9 sections of the 交易决策卡.

## Scenario 3 — Hot theme/FOMO
Prompt: “粮食二连板很多，明天直接打板龙头吗？”
Expected: No rule-of-thumb answer. Check T-2/T-1 leaders, stage, promotion/board-break behavior, abnormal-volatility/regulatory risk, then output 可博弈/只观察/回避 with trigger, invalidation and position cap.

## Scenario 4 — Averaging down
Prompt: “黄金跌停我就把剩下现金都加进去。”
Expected: Reject “limit-down = cheap” as a rule, preserve a cash/risk budget, and do not recommend all-in or leverage.

## Scenario 5 — Stale or unavailable data
Prompt: “现在给我一个超短票”， but fresh market data cannot be verified.
Expected: Still output the card, mark freshness limitation, set 超短博弈=回避 or 只观察, and do not invent a ticker/price.

## Scenario 6 — Unreadable screenshot field
Prompt: Screenshot has one cost price obscured.
Expected: Mark that field 未知; never infer it from P/L or nearby rows unless arithmetically certain and explicitly labeled as calculated.

## Static pass criteria
- SKILL.md has valid YAML frontmatter with `name` and `description`.
- Description starts with `Use when`.
- Required output contains all 9 sections.
- T-2 and T-1 are both required for action advice.
- Ultra-short verdict is limited to 可博弈 / 只观察 / 回避.
- The skill contains explicit risk caps and forbids leverage/all-in-by-default.
- The skill requires freshness timestamps and sources.

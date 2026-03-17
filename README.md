# 2026 NCAA Tournament — AI Prediction Experiment

**Can frontier AI models fill out a better bracket than you?**

Four leading AI models were given identical data — 68-team field stats, KenPom ratings, Vegas lines, and conference tournament results — and asked to predict every game of the 2026 NCAA Men's Basketball Tournament from the First Four through the National Championship.

No internet access. No injury updates. No human guidance on strategy. Just the data and a prompt.

## The Models

| Model | Champion Pick | File |
|-------|--------------|------|
| Claude Opus 4.6 | [See predictions](predictions/claude_opus_4_6.md) | `predictions/claude_opus_4_6.md` |
| ChatGPT 5.4 | [See predictions](predictions/chatgpt_5_4.md) | `predictions/chatgpt_5_4.md` |
| Gemini 3.1 Pro | [See predictions](predictions/gemini_3_1_pro.md) | `predictions/gemini_3_1_pro.md` |
| DeepSeek v3.2 | [See predictions](predictions/deepseek_v3_2.md) | `predictions/deepseek_v3_2.md` |

## The Rules

1. **Data only** — Models could only use the provided CSV and glossary. No web search, no external knowledge.
2. **Choose your own strategy** — Each model decided independently how to weight metrics, handle upsets, and build its bracket.
3. **Explain before you predict** — Every model had to state its methodology before making picks.
4. **Full bracket required** — Every game, every round, through a national champion.

## Repo Structure

```
├── README.md
├── data/
│   ├── 2026_NCAA_Tournament_Data.csv    # Full 68-team dataset
│   └── 2026_NCAA_Tournament_Glossary.md # Column definitions
├── prompt/
│   └── 2026_NCAA_Prediction_Prompt.md   # Exact prompt given to all models
└── predictions/
    ├── claude_opus_4_6.md
    ├── chatgpt_5_4.md
    ├── deepseek_v3_2.md
    └── gemini_3_1_pro.md
```

## About

Built by [@RheezyBuilds](https://x.com/RheezyBuilds) as part of the *Cursed With Knowledge* AI experiment series.

Follow along for scoring updates as the tournament plays out.

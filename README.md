# Friday Trading Recap

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**You keep making the same trading mistake. You just never reviewed it.**

Most founder-investors track their portfolio but never review their behavior. So the same discipline breaks -- holding past Day 21, watching P&L mid-session, sizing wrong when volatility spikes -- repeat every month. The loss isn't the position. It's the pattern you never caught.

This skill fixes that. Every Friday after market close, it pulls your actual week's trades, grades your discipline against your own rules, and walks you through a structured 6-section reflection. The lesson is written before Monday opens.

---

## What it does

- Pulls this week's closed trades and open positions from your Income Portfolio Google Sheet
- Calculates Day 21 adherence, 50% harvest rate, P/L, and new positions opened
- Grounds each section of the Toni Research Lab checklist in your actual numbers (so "where I lost discipline" names the specific position, not a vague feeling)
- Saves the completed reflection to Notion as a permanent record

---

## The 6 Sections

1. **What I did well** -- confirmed wins, discipline held, patience rewarded
2. **Did I follow my plan?** -- thesis defined before entry, levels respected, no boredom trades
3. **Best decisions this week** -- the one pass, size, or close worth repeating
4. **Where I lost discipline** -- named, specific, actionable
5. **Risk management check** -- daily limit, no averaging down, process ahead of emotion
6. **Monday improvements** -- one thing to repeat, one thing to stop

> "Review with honesty. Protect capital. Improve the process."
> -- Toni Research Lab

---

## How to use it

**Requirements:** [Claude Code](https://claude.ai/code) CLI + Income Portfolio sheet in Google Sheets

```bash
# 1. Install Claude Code
# https://claude.ai/code

# 2. Copy the skill file
mkdir -p ~/.claude/commands
cp friday-trading-recap.md ~/.claude/commands/edge-friday-recap.md

# 3. Run every Friday after US close (4pm ET / 10pm Vienna)
# In Claude Code: /edge-friday-recap
```

Schedule it so it runs automatically:
```
crontab -e
# Add: 14 22 * * 5 /path/to/claude -p "run /edge-friday-recap"
```

---

## Why it works

You already run a Monday Strategy and Friday Learnings loop in your business. You set the week's direction, score the result, and adjust. The compounding portfolio runs the same rhythm -- except most investors skip the Friday review entirely.

The systematic review loop is what turns experience into improvement. A single bad trade costs you money. The same bad trade repeated 12 times costs you a year's income.

This skill installs the Friday review loop in your portfolio the same way it runs in your firm.

---

## Built on

- [Toni Research Lab](https://toniresearchlab.com) trading recap checklist
- Edge income portfolio methodology (sell puts + spreads, 45 DTE, 50% profit target, Day 21 hard close)
- Claude Code Claude AI skill format

---

## See what a self-improving investing system looks like

This skill is part of the Strategy Sprints investing methodology -- the same systematic, probabilistic approach used to build and run repeatable income portfolios.

**[Start your free trial at strategysprints.com](https://strategysprints.com)**

Sprint Club members get access to 47+ AI skills for business and investing, including the full Edge income portfolio stack, weekly review templates, and the Monday Strategy / Friday Learnings operating rhythm.

---

MIT License -- Simon Severino / Strategy Sprints 2026

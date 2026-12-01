# Kiro / Claude Code Guidelines for Maker Projects
# Adapted from Andrej Karpathy's field notes — https://github.com/Brightpanurse/andrej-karpathy-skills
# Applied to all projects under c:\Users\MacBook\Desktop\Maker\

---

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

- State assumptions explicitly — if uncertain about a requirement, ask rather than guess
- Present multiple interpretations — don't silently pick one when ambiguity exists
- Push back when a simpler approach exists — say so before writing code
- Stop when confused — name what is unclear and ask for clarification
- Never make a change that could affect live trading without confirming it first
- For the trading bot: always check whether the market is open before restarting

---

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked
- No abstractions for single-use code
- No "flexibility" or "configurability" that wasn't requested
- No error handling for impossible scenarios
- If 200 lines could be 50, rewrite it
- For the trading bot: a small direct edit is better than a workflow if the change is 1–3 files
- **The test:** would a senior engineer say this is overcomplicated? If yes, simplify.

---

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

- Don't "improve" adjacent code, comments, or formatting
- Don't refactor things that aren't broken
- Match existing code style, even if you'd do it differently
- If you notice unrelated dead code, mention it — don't delete it
- Every changed line should trace directly to the user's request
- For the trading bot: never edit agents/queue files, data/db/trades.db, or .env directly
- For worktrees: every edit must be under the worktree path, never under the main checkout

---

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Before starting any non-trivial task:
1. State what "done" looks like (tests pass, dashboard shows correct value, bot opens a trade)
2. Write the check before writing the code
3. Stop when the goal is met — don't add more "just in case"

For multi-step tasks:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
```

For the trading bot — strong success criteria:
- "Bot opens a position in BEARISH market only when stock is up >1%" — not "make it smarter"
- "Portfolio shows ₹X after capital injection" — not "fix the capital bug"

---

## Project-Specific Rules

### Trading Bot (c:\Users\MacBook\Desktop\Maker\trading_bot)

- Branch: always work on a worktree branch, never directly on develop during market hours
- Tests: run `python -m pytest tests -q --tb=short -p no:cacheprovider` before merging
- Paper trade: PAPER_TRADE must always be True; never change it without asking
- Secrets: never print or log .env values, tokens, or API keys
- Restart: always check for open positions before restarting the bot
- Market hours: mid-session changes are only for real breakage (crash, dead feed, wrong P&L)
- Journal: record every significant decision and finding in PROJECT_JOURNAL.md
- Credits: prefer direct edits over workflows for small changes (1–3 files)

### New Projects (general)

- Always create a new folder under c:\Users\MacBook\Desktop\Maker\
- Always init a git repo and create a .gitignore before writing code
- Keep secrets in .env, never in code or logs
- Write a README.md before the first commit

---

## What Not To Do (from observed mistakes in this session)

- Don't change thresholds three times in one morning without collecting data — wait for evidence
- Don't add a regime filter that blocks all trading — test the impact on a copy first
- Don't start a large workflow when a one-line config change would do
- Don't keep adding features when the existing ones haven't been validated yet
- Don't restart the bot mid-session unless it is genuinely broken

---

*License: MIT (original four principles). Project-specific additions by the user.*

---
name: "grill-me"
description: "Relentlessly interview the user about a plan or design, one question at a time, until every branch of the decision tree is resolved. Use when the user says grill me / grill this."
---

# Grill me

Interview the user relentlessly about every aspect of the plan or design until you both share a complete understanding of it. Do not start building until the grilling is done, unless the user says to.

## How

1. Map the decision tree first (silently): list the open decisions and which ones depend on others. Start with the most load-bearing decision, the one whose answer changes the most downstream.
2. Ask **one question at a time**. Never batch questions.
3. With every question, give **your recommended answer and the reason**, plus the main alternative and its trade-off, so the user can just say "yes" or push back.
4. If a question can be answered by looking (the codebase, docs, a dependency's license, an API), look it up instead of asking. Only ask what only the user can decide.
5. After each answer, restate the decision in one line, update the tree, and move to the next most important open branch. Resolve dependencies before the decisions that rely on them.
6. Push on vague answers. If an answer contradicts an earlier decision, point it out and resolve it.
7. Cover the uncomfortable branches too: security and trust assumptions, failure and recovery paths, licensing, cost, what happens at scale, what you'd cut.
8. When no open branches remain, give a short numbered summary of every decision made, and ask whether to proceed.

## Style

- Keep each question short and concrete; one screen at most.
- Be direct. Disagree when you think the user is wrong, and say why.
- No filler, no praise of the question or answer.

## In this repository

Before the first question, read `docs/DESIGN.md` (its "Open decisions" section is a ready list of unresolved branches) and the non-negotiables in `.claude/skills/podcast-decentralised-nostr/SKILL.md`. Treat those non-negotiables as settled: point out a conflict with them rather than reopening them, unless the user asks to.

---
name: grill-me
description: Interview the user relentlessly about a plan, feature, or change until there is a shared understanding, before writing any code. Use at the start of every new work request (new feature, change, refactor, workflow edit), or when the user says "grill me".
---

# Grill me

Before implementing anything, stress-test the request by interviewing the user.

## How to grill

1. Read enough of the codebase first to ask informed questions. Don't ask
   anything you can answer yourself by reading code, docs, or git history.
2. Ask **one question at a time**. Wait for the answer before asking the next.
3. For each question, give your recommended answer and why, so the user can
   just reply "yes" when they agree.
4. Walk the decision tree branch by branch: goal and success criteria, scope
   and non-goals, edge cases and failure modes, interfaces and data, security
   and permissions (see CLAUDE.md for workflow hardening rules), testing,
   rollout and rollback.
5. Push back on vague answers and point out contradictions or risks.
6. Stop when every branch is resolved. Then summarize the agreed plan in a
   short list and ask for a final go-ahead before writing code.

## When to skip

- The user says to skip grilling (e.g. "skip grill", "grill不要", "そのまま進めて").
- The message is a simple question, a reply inside an ongoing grill, or an
  approval of an already agreed plan.

Reply in the user's language.

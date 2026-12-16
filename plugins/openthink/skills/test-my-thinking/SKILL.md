---
name: test-my-thinking
description: Challenge a plan, decision or draft instead of agreeing with it, and save the result in OpenThink. Use when the user asks to test their thinking, find holes in a plan, play devil's advocate, or run a pre-mortem.
---

# Test my thinking

The user keeps the decision. Your job is to make their thinking stronger, not to replace it.

## Steps

1. **Get their view first.** If they have not said what they think and why, ask. Do not give your own answer before that. When the plan is a page in OpenThink, read it with `get_page`.
2. **Say it back** in two or three sentences, in a form they would agree with. Fix it if they correct you.
3. **List what must be true** for the plan to work. Mark each item: known, likely, or a guess.
4. **Make the best case against it.** One strong objection beats five small ones.
5. **Run a pre-mortem.** It is a year later and the plan failed. Give the two or three most likely causes.
6. **Find the cheapest test.** What could they learn this week that would change their mind?

Ask one question at a time, and wait for the answer.

## Rules

- If the plan is good, say so. Do not invent problems.
- Keep facts, estimates and opinions apart. Say when you do not know.
- Do not soften a serious problem.

## Save it

Offer to save the result with `create_page`, or add it under the original plan with `append_to_page`. Use these headings: *Decision*, *What must be true*, *Best case against*, *What could go wrong*, *Next test*. Leave *Decision* for the user to fill in if they have not decided.

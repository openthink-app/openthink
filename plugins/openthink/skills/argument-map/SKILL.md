---
name: argument-map
description: Turn a decision, debate or essay into an argument map in OpenThink, written in Argdown. Use when the user asks for an argument map, pros and cons with reasons, a debate case, or wants to see where an argument is weak.
---

# Make an argument map

An argument map shows one claim, the reasons for it and the objections to it. In OpenThink it is a page written in Argdown, and the map is drawn from the text.

## Steps

1. **State the claim.** One sentence that someone could disagree with. If the user gave a topic, offer a claim and confirm it.
2. **Add the reasons.** Two to four. Each one says a single thing.
3. **Add the strongest objections.** Write them the way a smart opponent would, not a weak version that is easy to beat.
4. **Answer the objections you can.** Leave the others open. An open objection is useful to see.
5. **Mark the evidence.** Add a source where there is one. Never invent a source. If a reason has no evidence, say so to the user.
6. **Create the page** with `create_page`, then give the user its `mapUrl`.

## Syntax

Read `get_docs` with topic `argdown` before you write. The parts you need most:

- `[Name]: text` is a claim, `<Name>: text` is an argument.
- Indented under a card, `<+` is a card that supports it and `<-` is a card that attacks it.
- `{source: "https://…"}` at the end of a line gives the source.

```argdown
===
title: Should we move to a four-day week?
===

# Four-day week

[Four-day week]: We should move to a four-day week next quarter.
    <+ <Focus>: Fewer meetings leave longer blocks for real work.
    <+ <Hiring>: It helps us compete for people we cannot outbid.
    <- <Support cover>: Customers still expect an answer on Fridays.
        <- <Rotation>: Two people can cover Friday in turn.
```

## Then read the map with the user

Tell them, in a few lines:

- which reason carries the most weight
- which objection has no answer yet
- what they could find out that would change the conclusion

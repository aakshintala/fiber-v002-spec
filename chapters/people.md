# How people are modelled: identity, teams, audiences, who answers

Fiber ticket: aakshintala/fiber#5739. Written by design.

## Question


**How are people modelled?** Identity and login, teams, audiences (who may see a subject), who answers a card (one, either, or both), and acting on someone's behalf.

## Decisions

None yet.

## The inbox (#5750)

**What is a person's inbox?** It is the one place where everything addressed to a person lands, from every app and every role:
- things to decide (questions, approvals, permission asks);
- things to read (reports, research findings);
- threads where someone is waiting on them;
- things they asked to be reminded of.

It replaces yard's Needs you page, which lists only threads where the person owes the next post, so a report to read has nowhere to show (yard console, 2026-12-07).

To settle:
- the kinds of item, and how each one leaves the inbox: answered, read, done, snoozed or expired;
- order and grouping;
- what the sender sees: delivered, read, answered;
- how notifications follow from it;
- how it works with several people. A card that one, either or both must answer appears in each of their inboxes, and it leaves the other inbox when one answers;
- how audiences limit what shows.

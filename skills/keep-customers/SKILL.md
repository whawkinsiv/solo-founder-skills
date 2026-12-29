---
name: keep-customers
description: Use when paying customers cancel, fail to renew, or go quiet, when asked about churn, retention, failed or declined cards, cancellation flow, win-back, pausing, support, annual plans, referrals, upgrades, or when new customers only replace the ones who leave.
---

# Stop losing the customers you already won

Finish line: every loss in the last 90 days has a cause next to it, the ones that can come back have been written to, and the biggest cause has a fix in place.

## 1. List every loss

Read `MONEY.md`, then the payment provider and database. One row per lost customer: start month, months paid, last real use, why. Put each into one cause:

| Cause | How to tell |
|---|---|
| Card failed | The provider shows a failed payment and no cancellation |
| Never got set up | Paid and never reached the first real result |
| Stopped using it | Used it, went quiet, then left |
| Job done or out of season | Needs it for a while, or part of the year |
| Too expensive or found another | They said so, or moved |
| Business closed or sold | Nothing to fix, though the new owner may want it |

With few customers, don't average the causes away. Name how many are in each.

## 2. Work out what it's worth

- **Monthly churn** = average lost a month ÷ customers at the start of the month
- **Levels off at** = new customers a month ÷ monthly churn

Show both as they are now, and again with the fixable losses taken out. Example: 60 customers, 6 lost and 5 gained a month, is 10% and heads down to 50. If four of the six were fixable, it's about 3% and heads up to 150. That comparison is the reason to do this work instead of finding more customers, or the reason not to.

If the two numbers are close, retention isn't the constraint. Say so.

## 3. Get people back today

Write to everyone who left for a fixable reason in the last 90 days, starting with failed cards, because most of them never decided to leave. One message each:

> Hi Jo, your card was declined on March 3 and [app] switched your account off. That shouldn't have happened without a word from me, sorry. Everything you had is still there. This link updates the card: [link]. Reply if anything's in the way and I'll sort it out.

For people who never got set up: "Send me your list and I'll have it running by Thursday. If it isn't useful in a month, I'll refund you."

Check first that the account is still there and the link works. A refund, a pause, or free work in these messages is a promise the founder has to keep, so point out each one. The founder sends, unless they tell you to.

## 4. Fix the biggest cause

**Card failed.** Turn on the provider's automatic retries and its failed-payment emails. Keep access for about two weeks while it retries, show a banner with an update link, and end access only when retries run out. Look for code that cuts people off at the first failure. A card marked lost or closed won't work on retry, so those need the email. Stripe [retries up to 8 times in two weeks](https://docs.stripe.com/billing/revenue-recovery/smart-retries) by default on new accounts.

**Never got set up.** Do the setup for each new customer in their first week. Then use **activate-users**.

**Stopped using it.** Every Monday, list paying customers who've gone twice their usual gap without the main action. The founder writes to each about that action, not to "check in".

**Out of season.** Offer a pause, or a low price that keeps the data and the settings. Set the date it starts again, and remind them before it does.

**Too expensive.** Ask what they compared it to. If heavy users aren't the ones leaving, it's usually value and not price. A cheaper plan for lighter use can help. A discount for everybody costs more than it saves.

**Wrong customers.** If losses come mostly from one kind of buyer or one source, stop selling there.

**One big customer says "build this or we leave".** Find out the smallest thing that would do before agreeing to a date. Build only for money or a longer commitment in writing, and ask other customers whether they'd use it too. In the same week, write to five prospects like them, whatever the answer, because the next demand is worse if they're still most of the income.

## 5. Make leaving easy

Cancel in the app, in a few clicks, effective at once, with the end date shown. Ask one question, optional: "What made you decide?" You may offer one thing that fits the answer, such as a pause for people out of season. If they say no, it's done. Never hide the button or make people call. It breaks the law in many places, and it makes sure they never return.

A popup with half off for everyone teaches customers to threaten to leave. Points and badges don't fix any cause in the table.

## 6. Get more from the ones who stay

At the moment a customer gets a clear result, ask for one of these:

- pay for the year at ten months' price
- a sentence for the page, with their name
- one other person with the same problem

Answer support within a working day from one address, and log the reason for each message. Three of the same is the next fix. When someone asks for a refund, give it the same day, then ask what they expected and didn't get.

## 7. Reply and record

Lead with the causes and counts, then churn and where it levels off, now and after the fix. Then one job, which is the biggest fixable cause, with the change you made and the messages to send today. Put the smaller causes under "after that". End with:

> **Pass:** [count] of the [count] who left over [cause] are back by [a date within three weeks], and no more than [count] leave next month. **If it misses:** [what changes].

In `MONEY.md`, save the churn, the causes as counts, and the test. If the file is new, use these headings: This week's job, Numbers, Decisions, Parked, Log. If another job there is still open, say which comes first.

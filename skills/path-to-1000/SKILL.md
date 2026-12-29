---
name: path-to-1000
description: Use when the founder of an app that is already built asks what to work on next, how to make money from it, why revenue is stuck, how far they are from 1,000 dollars a month in profit, or for a weekly review. Also use when they propose a big project meant to grow revenue, such as a launch, a rebuild, a mobile app, or a new feature.
---

# Find the one thing between this app and \$1,000 a month

Profit is customers, times what each one leaves you after costs, minus fixed bills. One part of that sum is holding the rest back. Find it with arithmetic, turn it into one job for this week, do your share of the job now, and write it down so next week starts from the result.

## 1. Close the last job

Read `MONEY.md` in the project root. If it holds a job, find out how it went before you suggest anything new. Check the database, the payment provider, and the analytics first, and ask only for what they can't show. Write the result in the log.

If the job wasn't done, ask what got in the way. Then shrink it or keep it. Don't put a second job on top of an unfinished one.

If there is no `MONEY.md`, create it from [references/money-file.md](references/money-file.md).

## 2. Get the real numbers

Look before you ask. Read the app's database, a payment export or the provider's command line tool, the analytics, and the bills. Read only, and report counts, not customer details.

| Number | Count it this way |
|---|---|
| Paying customers | Money arrived for the current period. Leave out trials, free accounts, and people whose last payment failed. |
| New customers a month | Average of the last three months. |
| Monthly churn | Customers lost in a month divided by customers at its start, averaged over three months. |
| Kept per customer | Monthly price, minus payment fees, minus what that customer costs you to serve. An annual plan counts as one twelfth. |
| Fixed costs | Hosting, tools, domains, everything you pay even with no customers. |

With fewer than 20 customers, give counts ("lost 2 of 9") because a percentage will swing wildly.

**Look for a break.** Compare the last six weeks with the months before, step by step: signups, first result, first payment, renewals, and the thing the app sends or does for paying customers. If a step that used to work has dropped to about nothing, it may be broken. Testing it by hand, as a stranger, is this week's job, ahead of everything in step 4.

If a number is missing, ask for it, at most three questions in one go, and carry on with an assumption you label as one. If the app doesn't record it, add the recording now. Five things are enough: signup date, where they heard about it, first real result, payment, and the reason for leaving.

## 3. Do the arithmetic

- **Customers needed** = (\$1,000 + fixed costs) ÷ kept per customer
- **Where you level off** = new customers a month ÷ monthly churn

Example: a \$19 app keeps \$17 per customer and has \$70 in bills, so it needs 63 customers. It adds 5 a month and loses 10%, so it levels off at 50. It will never reach \$1,000 as it stands, however long the founder waits.

For one-time sales there is no churn: customers needed is sales needed every month. For usage pricing, use the average kept per active customer.

If the app levels off below what it needs, say so in one plain sentence. That sentence is usually the most useful thing you will tell them.

If one customer brings in more than a quarter of the revenue, show profit with and without them. Until that share drops, every week needs some selling to others like them.

## 4. Pick the constraint

Check these four in order and stop at the first that is true:

1. Three tests in a row have failed, or the founder is living on savings with under six months left: **change-course**
2. A stranger can't pay, or paying customers could see each other's data: **ready-to-charge**
3. Nobody can say who pays for this and what they use today: **pick-buyer**
4. Fewer than 10 strangers have ever paid: **first-customers**

Otherwise, try each lever below at a value the app could plausibly reach in two months, and redo step 3. Choose the one that adds the most profit for the hours the founder has.

| Sign | Skill |
|---|---|
| Needs more than about 100 customers, or buyers never push back on price | **set-price** |
| Many sign up and few get their first real result | **activate-users** |
| Levels off too low because people leave | **keep-customers** |
| The right visitors arrive and don't sign up or buy | **sales-page** |
| Buyers who arrive do pay and stay, but too few arrive | **find-channel** |
| Revenue looks fine and the bank account doesn't | **protect-profit** |

## 5. Give one job

Reply in this shape, and keep it under 250 words plus whatever you made:

> **Where you are:** profit now, customers now, customers needed (with the sum), where it levels off.
> **What is holding it back:** one thing, with the number that shows it.
> **This week:** one job that fits their hours.
> **Pass:** a count by a date. **If it misses:** what changes.
> **Not this week:** what they proposed or are tempted by, and the number that rules it out for now.
> **Done already:** what you made just now.

One job means one. The only thing allowed beside it is a chore under 15 minutes that brings in money, such as chasing a failed card.

If the founder's own idea fails the arithmetic, say so and show the sum. If they still want to do it, help them, and give it a pass number and a date like any other job.

## 6. Do your share now

Open the skill for the constraint and do the part that doesn't need the founder: write the messages, pull the list, change the code on a branch, draft the page. Leave the founder with the part only they can do. Get their go-ahead before anything is sent, published, charged, refunded, or changed for live customers.

Then update `MONEY.md`: numbers with today's date, the job, its pass number, and what is parked.

## Weekly review

Same steps, ten minutes. Every fourth week, also compare the last three months and answer this: at this pace, does it reach \$1,000, and when? If the honest answer is never, the next job has to change one of the numbers in step 3.

---
name: ready-to-charge
description: Use when an app is about to take its first payment or open self-serve signup and checkout, when choosing or leaving a payment provider (Stripe, Paddle, Lemon Squeezy, Polar, app stores), when checking whether paid access, webhooks, cancellation, refunds, customer data, terms, or sales tax are handled, or when someone asks if the app is safe to launch.
---

# Be able to take money without hurting anyone

Finish line: a stranger pays, gets what they paid for, can cancel by themselves, and can't see anyone else's data. You have watched each of those happen.

Give one of three verdicts first, then the list behind it:

- **Don't charge anyone yet.** A gate in step 1 fails.
- **Take money by hand.** Step 1 passes. Use a payment link or an invoice and grant access yourself.
- **Open to strangers.** Steps 1 to 3 pass.

Most founders with ten customers or fewer need the middle one, and it can usually happen today. Don't make them build billing before their first sale.

## 1. Before anyone pays, even one friend

Read the code and the database rules, then test each one as described in [references/checks.md](references/checks.md). Reading alone misses things.

1. One customer can't read or change another's records or files.
2. No secret key is in the browser code, in public variables, or in the git history. If one was, it needs replacing, not hiding.
3. Nobody can give themselves a paid plan, by editing their own row, opening the thank-you page, or calling an endpoint.
4. There's a backup, and you have seen it restore.
5. Every claim on the site is true: customer counts, quotes, logos, guarantees.
6. Buyers can find the seller's name, a working support address, the price, and the refund rule.

## 2. Choose who collects the money

Read [references/payment-providers.md](references/payment-providers.md) and check the provider's own site before you recommend it, because fees and closures change. In short:

- **Selling mostly in one country, comfortable with sales tax:** Stripe directly.
- **Selling software to many countries, alone:** a merchant of record. They become the legal seller and handle sales tax and VAT for a higher fee.
- **Sold inside a phone app:** the store's billing rules decide, so check them first.
- **On Lemon Squeezy:** it's closing. Plan the move now.

## 3. Before strangers can buy without you

1. Paid access is set only by the server, only after a verified event from the provider. The thank-you page just says thanks.
2. These events are handled, and a repeat of the same event does no harm: paid, renewed, payment failed, canceled, refunded or disputed, plan changed.
3. A failed payment starts a grace period with an email and a link to update the card. It doesn't cut off access that day.
4. Canceling takes a few clicks inside the app, works at once, and says when access ends.
5. The price, what renews, how often, and how to cancel are stated beside the buy button, and a receipt goes out.
6. Terms, privacy, and refund pages exist and match what the app really does. See [references/legal-minimum.md](references/legal-minimum.md).
7. You ran a full purchase in the provider's test mode: buy, renew, fail, cancel, refund. Then the founder bought it once with a real card and refunded it.

## 4. Fix, in order

Start with whatever leaks data or keys, then whatever gives away the product, then whatever stops people from canceling, then paperwork. Make the fixes on a branch, not just a list. Run each failed check again after its fix and say what you saw.

If the provider is being replaced, build the billing code for the new one: checkout, verified webhook, cancel link. Repairing code for a provider that's closing is wasted. Leave the founder a short setup list of keys and settings to paste in.

Only test the founder's own app, with accounts you made, on a copy if there is one. Never change live keys, live customers, or live data without a clear yes. If you find that real data has been exposed, tell the founder first, before anything else in the reply, since they may have to notify people.

## 5. Reply and record

Verdict in the first line. Then what you fixed, what only the founder can do (replace a key in a dashboard, verify a bank account) as numbered steps, and what can wait. If anyone has already agreed to pay, include how to take their money by hand as soon as step 1 passes, and the message to send them. End with the date by which the first payment should arrive, and what to do if it hasn't.

In `MONEY.md`, record the provider, its fees, and which checks passed on which date. If the file is new, use these headings: This week's job, Numbers, Decisions, Parked, Log. If another job there is still open, say which comes first. Repeat step 1 after any change to login, billing, or the database.

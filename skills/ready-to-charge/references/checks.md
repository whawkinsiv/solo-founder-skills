# How to test each check

Use two accounts you made, A and B, on the founder's own app. Prefer a staging copy or the provider's test mode. Write down what you did and what came back. "The code looks right" is not a result.

## Customers can't see each other's data

1. List every table and storage bucket that holds customer data. For each, find the rule that limits rows to their owner. A table with no rule fails.
2. Sign in as A. Take the id of one of B's records from the database and request it through every route that reads, changes, exports, or deletes that kind of record. Each must refuse.
3. If the browser talks to the database directly (Supabase, Firebase), call its public address with only the public key and no sign-in. Ask for every table. Anything that returns rows fails. This mistake is common: in September 2026 [UpGuard](https://www.upguard.com/blog/everything-everywhere-systemic-data-exposure-in-supabase-apps) counted more than 16,000 Supabase databases with readable tables, over half of them holding personal information.
4. Open a private file's address in a signed-out window.
5. Look for shared caches or background jobs that keep one customer's result and could show it to the next.

A policy that says "signed-in users can read" is not the same as "owners can read". Read the condition itself.

## No secrets are exposed

- Search the code for variables marked public to the browser (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `PUBLIC_`) whose value is a secret, service, or admin key.
- Build the app and search the built browser files for key prefixes such as `sk_live`, `sk-`, `whsec_`, `service_role`.
- Search the git history, not only the current files.
- A key that was ever public must be replaced at the provider. Removing it from the code doesn't undo the exposure. Put the new one in place before turning the old one off.

## Nobody can give themselves a paid plan

- Signed in as a free user, open the thank-you or success address directly.
- As the same user, try to update your own profile or plan row through the database's public address. A rule that lets people edit their own row often lets them edit the plan column too. Move plan and usage into a table only the server can write.
- Call the paid features' endpoints as a free user. The check has to be on the server, not a hidden button.
- Send the webhook endpoint an unsigned request that claims a payment. It must refuse.
- Send the same valid test event twice. Access and credits must be granted once.

## Billing events do the right thing

In test mode, trigger each and look at what the customer sees and what the database says:

| Event | Should happen |
|---|---|
| First payment | Access starts, receipt arrives |
| Renewal | Access continues, no duplicate welcome |
| Payment fails | Email with an update link, access kept through the grace period |
| Retries run out | Access ends, data is kept for a stated time |
| Cancel | Access continues to the paid-through date, then ends |
| Refund or dispute | Access ends or drops to the old plan, founder is told |

Stripe's test clocks can move a subscription forward in time so that you don't have to wait for renewals.

## The backup works

Restore the latest backup to a separate database and open one record. If the hosting plan doesn't include backups, schedule an export and store it somewhere else.

## The rest

- Sign up, reset a password, and buy on a phone, with email that arrives.
- Error reporting is on and reaches the founder.
- There's a spending limit on anything that bills per use (AI, texts, maps).
- Signup, login, and AI endpoints limit how often one person can call them.

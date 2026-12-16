# Edge and error cases

Use to review the **Errors & recovery** table and edge/error/permission AC. Each line is a question the docs
must answer. Skip groups that do not apply to the feature; do not write "N/A".
General sources: NN/g, OWASP, Martin Fowler, Stripe, W3C, web.dev; Shopify source: shopify.dev (read via the
local Shopify plugin).

## Screen states

- **Empty**: first use, no search results, everything deleted. The screen says why it is empty and offers a way to start.
- **Loading, empty, error** are three different states; docs separate all three.
- **Many**: the expected maximum count, and what happens beyond it (pagination, block, warn in advance).
- **Long**: long names, translated strings 200–300% longer than English; UI uses no fixed widths.

## Errors

- **User-side error**: message near the error, says what is wrong and how to fix it, keeps entered data.
- **System-side error**: fail safe, expose no internal details, lose no saved data, offer a retry.
- **Partial success**: which part was written, which was not, is there rollback, which part a retry reruns.
- **Connection lost**: report immediately; does an already sent action keep running; what is seen on reopen.

## Permissions and multi-shop

- Who can view, edit, delete; what staff without permission see (hidden, locked, message).
- All data belongs to one shop: other shops cannot see it, editing an ID in the URL cannot open another shop's data.
- Permission changes mid-way (revoked while working): where it stops, what has been written.

## Concurrency and repeats

- Two people or two tabs doing the same thing: detect the conflict before writing, who wins, what the other sees.
- Double click, reload mid-way: no duplicate records (idempotency).
- A background job is running and a second of the same kind starts: block, queue, or track together.

## Shopify

- **Webhook** must return 200 within 5 seconds; push heavy work to the background.
- Webhooks can **arrive more than once** (dedupe by `X-Shopify-Webhook-Id`) and **out of order**, even
  within the same topic.
- **GraphQL Admin**: max 250 items per page, pagination up to 25.000 objects; beyond that use bulk operations.
  Rate limits are per shop: a 1.000-record run must not break the app's other Shopify flows.
- **Scope**: which scopes the feature needs (`write_customers`…), what happens for shops installed with old scopes.
- **Uninstall then reinstall**, billing plan change: are data and permissions kept or reset.
- **Theme**: how it displays on themes without app block support (vintage).

## Time and language

- Store UTC; display in the shop timezone; store future events with an IANA zone; DST hours that do not exist or repeat.
- Dates, numbers, currency per locale; no string concatenation; all 6 locales: en, de, es, fr, it, ja.
- Exported file content (CSV, email): fixed language or per locale, state which.


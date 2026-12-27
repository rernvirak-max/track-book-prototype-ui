# Track Book — Milestone 1 agreed changes

This note lists the rules Songhy agreed for Milestone 1. It matches the clickable prototype and can be sent to the client.

## 1. Public front page

The public page focuses on helping shop owners manage **sales, inventory, and expenses** and understand **real profitability**.

The MVP advertises only features that are in this build:

- Counter sales (POS) and receipts
- Inventory and low-stock alerts
- Expenses
- Profit figures: net sales, COGS, gross profit, operating expenses, net profit, and margin
- Staff roles, documents, and subscription plans

Out of scope for this MVP, and not advertised:

- Khmer-language UI
- KHQR or other online payment checkout
- Shop websites or storefronts
- Native mobile apps

## 2. Dashboard and financial reporting

These figures are shown separately:

| Figure | Meaning |
| --- | --- |
| Net sales | Completed sales after discounts. Voided sales are excluded. |
| COGS | Cost of goods sold for those completed sales. |
| Gross profit | Net sales − COGS. |
| Operating expenses | Recorded expenses **except** Stock purchase. |
| Net profit | Gross profit − operating expenses. |
| Profit margin % | Net profit ÷ net sales. |

“Estimated profit” is renamed **Net profit**.

Product and stock purchases are inventory. They are **never** counted as operating expenses, so they are not subtracted twice (once as a purchase and again as COGS when the goods sell).

## 3. Supplies

A product can be marked **Supply, not for sale** (bags, packaging, and similar items).

- Supplies do not appear in Sell.
- Supplies do **not** count toward the plan’s product limit.
- Supplies are excluded from merchandise inventory value.

## 4. Product and user limits

Super Admin sets product and user limits on each plan.

- Only **sellable** products count toward the product limit.
- At the limit, adding a new sellable product or user is blocked with an upgrade message.
- Existing products and sales keep working.
- A downgrade **never deletes** products, staff records, or shop data. The shop may be over the new limit until it upgrades or reduces usage.

## 5. Subscription expiry

Periods below are the defaults. Super Admin can edit them in Settings.

### Free trial

1. **7 days** full access from registration.
2. Then **7 days** read-only.
3. Then the shop is **suspended**.
4. Data is retained until **day 30 from registration**.

### Paid plans

1. In-app renewal reminders **7, 3, and 1 day** before expiry.
2. **3-day grace period** after expiry, with full access.
3. **Read-only from day 4 to day 30** after expiry.
4. **Suspended from day 31 to day 90**, with data kept.
5. **After day 90** the account becomes **eligible for deletion only**.

There is **no automatic deletion**. Permanent deletion happens only when Super Admin approves it from the due-for-deletion list.

### Read-only

Users can view records, reports, and inventory, and download or export their data. They cannot create or modify transactions.

### Renewing

Renewing restores access and existing data, unless the account was permanently deleted.

## 6. Renewal date rule

- **Early renewal** (before expiry): the new period extends from the **current end date**.
- **Renewal during the 3-day grace period**: the new period extends from the **original expiration date**.
- **Renewal after the grace period**: the new period starts from the **payment date**.

## 7. Advance deletion notice

For accounts approaching eligibility for deletion:

- Email to the registered address **30 days** and **7 days** before the eligibility date.
- A warning banner when they log in.
- The account appears on the Super Admin **due-for-deletion** list.

In this prototype, emails are previews and sent-log entries. No real mail is sent. Nothing is deleted until Super Admin approves it.

## 8. Super Admin settings

Settings has editable number fields for:

- Trial days
- Trial read-only days
- Grace days
- Read-only period
- Suspension period
- Data retention period
- Trial data retention (days from registration)

Expiry logic and mock shop states use these values instead of hard-coded dates.

## 9. Documents

**Download latest records** exports the shop’s current sales, expenses, products, and stock at any time, including in read-only mode.

**Quarterly customer backups** are files the shop can download for its own records. They are separate from **daily server database backups**, which the platform keeps to recover the service.

## 10. Telegram alerts

Super Admin Telegram alert previews cover:

- New registrations
- Subscription requests
- Plan upgrades
- New orders

The prototype shows the message text only. The live build would send for real.

## Mock shops for review

Password for every mock shop: `demo123`.

| Stage | Login |
| --- | --- |
| Active paid shop | `demo@example.com` |
| Trial, full access | `trial@example.com` |
| Trial, read-only | `trialro@example.com` |
| Paid, grace period | `grace@example.com` |
| Paid, read-only | `readonly@example.com` |
| Suspended | `suspended@example.com` |
| Due for deletion | `deletion@example.com` |

Super Admin: `admin@platform.com` / `admin123`.

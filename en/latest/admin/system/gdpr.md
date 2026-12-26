# GDPR & Privacy

The General Data Protection Regulation (GDPR) is a data protection law that affects any website which collects personal information from visitors in the European Union. This includes IP addresses, names, emails, order details, and other identifiable data.

Vale includes a set of built-in privacy controls to help you comply with GDPR and similar data protection regulations. These tools cover data minimization, consent management, user rights, and secure data handling.

::: warning
These tools help you implement privacy-respecting practices, but full legal compliance depends on your specific jurisdiction and use case. Consult a legal advisor if you have questions about your obligations.
:::

## IP Address Privacy

Control how visitor IP addresses are stored across analytics, comments, and form submissions.

Go to **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#ip-address-privacy) → Privacy & Data Rights** and choose one of three modes:

| Mode | Description |
|---|---|
| **Store full IP address** | Store the complete IP address |
| **Mask last octet** | Store only the first three octets (default) |
| **Don't collect IP addresses** | Do not collect or store IP addresses at all |

This setting applies to:
- Analytics pageview logs
- Comment submissions
- Form submissions

## Data Retention

Every retention window lives in one place: **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#data-retention) → Data Retention**. The sweep runs with the scheduled cron and is not tied to a feature switch, so turning analytics, consent or comments off does not freeze the data they already collected.

| Data | Default | What happens |
|---|---|---|
| Pageviews | 90 days (minimum 1) | Rows deleted |
| Consent log | 365 days (minimum 30) | Rows deleted |
| Approved and pending comments | Off | Author name, email, IP and website removed; the text stays in the thread |
| Spam and trashed comments | Off | Rows deleted |
| Form submissions | Off | Rows deleted |
| Abandoned carts | Off | Rows not touched within the window are deleted |
| Withdrawal requests | Off | Rows deleted; keep at least the limitation period for consumer claims |

`0` keeps that data type indefinitely. Cleanup is a scheduled task: if cron is disabled, the records stay in the database until it is enabled again.

**Run Retention Now** (top right of the Data Retention card) runs the same sweep once, immediately, using the saved windows — it never applies values you have typed but not saved yet. A short summary of what was removed or anonymized appears as a flash message at the top of the page. Orders and invoices are never deleted automatically, newsletter unsubscribe records are kept as a suppression list, and revisions, backups and application logs follow their own manual policies.

## Cookie Consent Banner

Vale includes a customisable cookie consent banner displayed to new visitors.

Configure it in **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#cookie-consent) → Cookie Consent**:
- **Enabled/Disabled** toggle
- Banner message text
- Accept button label
- Consent is stored in the first-party `vl_consent` cookie (180 days); nothing is written until the visitor makes a choice
- Decisions are logged server-side; configure how long in **Legal & Compliance → Data Retention → Consent Log**

## Double Opt-In for Newsletter

All newsletter subscriptions go through **double opt-in** by default: subscribers receive a confirmation email and must click the verification link before being added to your list. This ensures only genuine, consenting subscribers are recorded.

## Unsubscribe Links

Every email campaign sent by Vale includes a one-click unsubscribe link in the footer. Clicking it immediately removes the subscriber without requiring a login.

## Account Deletion & Anonymization

Vale provides two approaches for handling user accounts: **anonymization** (preserves records) and **deletion** (removes the account).

### Self-Service Account Deletion

Logged-in users can delete their own account from **My Account → Manage Account**. This requires the **Enable users to delete their own accounts** setting to be enabled (it is by default).

Go to **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#privacy-and-data-rights)** to configure:

| Setting | Description |
|---|---|
| **Enable users to download their own data** | Shows a "Download Data" option in the account page. |
| **Enable users to delete their own accounts** | Shows a "Delete My Account" option in the account page. |

When a user deletes their account:
1. Profile information is anonymized and addresses cleared.
2. Comments keep their text and email address for record continuity, while the author name, IP address and website are removed.
3. Active subscriptions are cancelled at the payment gateway.
4. Newsletter subscription is set to "unsubscribed".
5. Order history is preserved but unlinked from the account.

::: info
Keeping the comment text and email is deliberate: the content stays readable in existing threads and remains available if a comment is later needed to establish, exercise or defend a legal claim (GDPR Art. 17(3)(e)). Document this retention in your privacy policy and delete it once the limitation period has passed. Order records carry the same legal-claims and tax-accounting basis; their billing data is not erased by account deletion.
:::

### Admin Actions

Admins can manage user accounts from **Users** in the admin panel. Each user row offers three actions:

| Action | Description |
|---|---|
| **Edit** | Open the user edit modal. |
| **Anonymize** | Anonymize the user's data while preserving their email for record continuity. |
| **Delete** | Permanently delete the user account. Posts and media move to you, comments are anonymized, orders are preserved. |

#### Anonymize

The **Anonymize** action performs a privacy-preserving soft deletion: the profile and comment author details are anonymized, the email is preserved for record continuity and legal claims, subscriptions are cancelled at the gateway, the newsletter is unsubscribed, and orders are preserved but unlinked.

#### Delete

The **Delete** action permanently removes the user account: posts, pages and media move to the administrator who deletes it, comments are anonymized to preserve discussion threads, orders are preserved but unlinked, and subscriptions are cancelled at the gateway.

::: warning
Deleting a user account cannot be undone. Anonymization is recommended for GDPR compliance as it preserves order history and financial records.
:::

#### Bulk Actions

Admins can select multiple users and apply **Activate**, **Deactivate**, or **Anonymize** actions in bulk from the user list.

## Data Portability & Export

Vale can export user data as JSON for GDPR data portability requests. The user download covers profile details, addresses, every order, the active subscription, comments, form submissions, consent records, withdrawal requests and the newsletter subscription. Orders are read in pages, so the export is not capped at a fixed number of records.

For full site migration (all content, users, products, orders, settings, etc.) between Vale instances, use the **Export/Import** tools in **[Settings](../settings/) → [Maintenance](../settings/maintenance) → [Data Export / Import](../settings/maintenance#data)** or the [CLI export/import commands](./cli/import-export#export).

### Enabling Exports

Go to **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#privacy-and-data-rights)** and turn on **Enable users to download their own data**. Once enabled:
- Users see a **Download Your Data** section in their profile.
- The account page renames from **Delete Account** to **Manage Account**.

### Admin Export

Admins can export any user's data from the admin panel without logging in as that user. The export includes:
- Profile information and addresses
- Orders with billing and shipping details
- Active subscriptions
- Comments
- Form submissions matched by email
- Consent records linked to the account
- Withdrawal requests matched by email or order
- Newsletter subscriber records

Sensitive fields such as payment tokens, transaction IDs, and internal identifiers are automatically removed from exports.

## Legal Pages

Link your legal pages so they appear on checkout and in order emails:

Go to **[Settings](../settings/) → [E-Commerce](../settings/ecommerce/) → [Legal & Compliance](../settings/compliance)** and set:
- **Privacy Policy** page
- **Terms & Conditions** page
- **Return Policy** page

Visitors must accept the Terms & Conditions during checkout (configurable).

## CAPTCHA & Spam Protection

Protect forms and comment submissions from automated abuse. Supported CAPTCHA methods are configured per-form and in **[Settings](../settings/) → [Discussion](../settings/discussion)**:

- hCaptcha
- Google reCAPTCHA v3
- Cloudflare Turnstile
- Math question (no API key required)
- Honeypot hidden field

See [Spam Prevention](./spam) for the full guide.

::: tip SEE ALSO
- [Analytics](../marketing/analytics): pageview collection and geolocation.
- [Newsletter](../marketing/newsletter): subscriber consent and double opt-in.
- [Spam Prevention](./spam): CAPTCHA and honeypot configuration.
:::

# Legal & Compliance

The **Legal & Compliance** tab collects the legal checklist, the policy pages and the consumer-rights features of your store. It is a top-level Settings tab, separate from E-Commerce, so it stays one click away whether or not the shop is enabled.

The tab is split into five sub-tabs: **Legal & Compliance Profile**, **Cookie Consent**, **Privacy & Data Rights**, **Legal Pages** and **Data Retention**.

::: warning NOT LEGAL ADVICE
The profile reports what is commonly expected where you operate and whether a page or setting is configured. It never states that your store is legally compliant. Confirm your documents and processes with a qualified adviser.
:::

## Country profile

Open **Settings → Legal & Compliance** and choose the **Country of operation**. Vale resolves it to a region and lists the documents and settings that region commonly expects, each marked **Required** or **Recommended**.

| Suggested region | Suggested banner | Typical requirements |
|------------------|------------------|----------------------|
| European Union / EEA | Opt-in | Privacy policy and withdrawal required; consent, 30-day price and verified reviews expected |
| Germany / Austria | Opt-in | Imprint, privacy policy, terms and withdrawal required |
| United Kingdom | Opt-in | Privacy policy and withdrawal required |
| United States | Opt-out | Do Not Sell or Share control required |
| Canada | Opt-in | Privacy policy and consent banner required |
| Australia / New Zealand | Opt-in | Privacy policy and consent banner required |
| No specific profile | Opt-in | Generic recommendations |

Each row shows a status:

| Status | Meaning |
|--------|---------|
| **Configured** | The page or setting that satisfies the item is in place |
| **Partial** | Something is on but incomplete, for example only the simple cookie notice instead of the full banner |
| **Missing** | Nothing is configured for this item yet |
| **Not in Vale yet** | The item has no corresponding Vale module |
| **Handled outside Vale** | You recorded that the item is handled elsewhere |

**I handled this myself** stores the date you acknowledged the item and removes it from the dashboard advisories. It does not mark the document as configured; unticking the box removes the record.

**Use this banner model** turns the cookie consent banner on and sets the US opt-out control to match the suggested region — on for opt-out regions, off otherwise.

When E-Commerce is disabled, the shop-related rows (return policy, withdrawal, digital withdrawal waiver, lowest price, verified reviews, warranty) are hidden and are not reported as open items. They come back automatically when the shop is enabled.

## Open items

The panel shows an **Open items for this profile** box under the checklist, and the dashboard keeps a matching advisory list. Every entry links to the screen that fixes it: a missing policy page, the consent banner switched off (which also lets third-party captchas load before a choice), advertising or unclassified scripts loading before consent, or the US opt-out left off. Items marked **I handled this myself** are skipped.

## Policy pages

Pick the pages that hold your documents. Privacy, terms and returns are linked from the checkout and from order confirmation emails; the imprint is linked from the site footer.

| Setting | Document |
|---------|----------|
| **Privacy Policy Page** | Privacy policy |
| **Terms & Conditions Page** | Terms and conditions |
| **Imprint Page** | Legal notice with business name, address, contact and registration details |
| **Return Policy Page** | Return and refund policy (shop only) |

Click **Create a new page →** to open the page editor in a new tab.

### Footer menu

Under **Legal Pages**, the **Footer menu** card reports whether a footer menu exists and whether it has a Legal column. **Add Legal section** adds the Legal column with the selected policy pages; **Create footer menu** creates the menu first. If no footer menu exists, the policy pages are printed as a plain row in the footer instead.

## E-invoices (EN 16931)

Germany requires structured e-invoices for business customers from 2027 (2028 for smaller businesses); cross-border EU business invoices follow from 2030. The card is shown in the **Legal & Compliance Profile** sub-tab only when E-Commerce is enabled and the shop country is in the EU.

- **Issue EN 16931 e-invoices**: turns on the extra invoice downloads — **XML** (XRechnung, UBL 2.1) and **ZUGFeRD** (PDF/A-3B with the invoice data attached). Nothing is generated while the toggle is off. See [Orders → E-Invoices](../ecommerce/orders#e-invoices-en-16931) for where the downloads appear.
- **Invoice number prefix**: opens once the toggle is on. Numbers stay random and unique, for example `INV-9F3A1C7E5B2D4A68`; the law requires every invoice number to be unique, not a gap-free run. Changing the prefix later does not renumber invoices that already exist.

Both downloads are built from the frozen invoice snapshot, so an older version of an invoice keeps producing the document it was issued with.

## Online withdrawal

Enable **Online withdrawal function** to publish a withdrawal page for customers. This requires E-Commerce to be enabled.

- The page is labelled **Withdraw from contract here** and its submit button **Confirm withdrawal**, the wording EU consumer rules expect for the online withdrawal button. It is linked from the checkout (**Right of withdrawal**) and from order confirmation emails — the email states the withdrawal period and adds a **Withdraw this order online** link that arrives with the order number already filled in; the panel's **Open the withdrawal page** link opens it directly.
- A customer enters their name, the order number and the email address from the order confirmation, optionally the items concerned and a reason, and confirms the declaration. The name is required; it is filled in automatically only when the order number and its billing email match.
- A declaration that arrives after the withdrawal period is still recorded and flagged **Late** for review — submission is never refused because the deadline passed.
- When the email matches the order's billing address, the declaration is linked to the order automatically. A declaration with an unmatched email is still recorded, without the order link.
- The customer receives a confirmation email with a unique reference; the shop receives a notification with a link to the declaration.
- Declarations are listed under **Orders → Withdrawals** and can be searched by reference, order, name or email. Statuses: **Pending**, **Accepted**, **Rejected**, **Completed**. Open a declaration to change its status and keep an internal note.
- The order itself keeps its own status: an order can be shipped and withdrawn at the same time. The order page shows a **Withdrawal declared for this order** banner with the reference, date and status, linking straight to the declaration.
- The shop receives an email for every declaration (**New withdrawal request**) at the address set under **Settings → General → Site → Admin email**, falling back to the mail sender address when none is set.
- **Who pays the return shipping?** is shown on the checkout and withdrawal pages. EU consumer law requires telling customers before they order who pays for returning the goods.

### Digital withdrawal waiver

When **Digital withdrawal waiver** is on, a **Digital withdrawal waiver** switch appears in the product editor for digital content. At checkout, an order containing such a product requires the customer to agree that the download starts immediately and that the withdrawal right ends with it. The period shown comes from **E-Commerce → Product → Cancellation & Refund Settings**.

## Online cancellation button

Enable **Online cancellation button** to publish a page where customers cancel a subscription without signing in. It requires Memberships (subscriptions) to be enabled and works independently of the withdrawal function.

- The page is served at `/cancel-contract`, labelled **Cancel contracts here**, and is linked from the membership plans page, the account subscription page and the footer Legal column — the label is the one German law prescribes for the cancellation button (§312k BGB for consumer contracts with ongoing obligations).
- The customer enters the subscription order number (for example `SUB-1A2B3C4D`) and the email address used for the order. A declaration is only accepted when both match the stored order, so nobody can cancel another customer's subscription.
- The cancellation runs through the same path as **Account → Subscription → Cancel Subscription**: Stripe agreements end at the period end, PayPal agreements terminate immediately, and the subscription keeps its status until the provider confirms it.
- The confirmation page shows the contract, the reference, the date and time the declaration arrived and the date access ends, and can be printed or saved as PDF. The customer also receives the same details by email.
- Submitting the form again for an already cancelled contract changes nothing and repeats the confirmation instead of cancelling twice.

::: tip
State the cancellation button in your terms and link the page from the footer. The panel's **Open the cancellation page** link opens the page directly.
:::

## Warranty and guarantee

**Warranty & guarantee** is a free-text field in the same panel. Its content is printed at the checkout, in the **Additional Information** block under the billing fields, and the checklist row turns **Configured** as soon as the field has text.

State how long the statutory liability for defects lasts in your jurisdiction and what a voluntary guarantee covers, including who provides it and for how long. Consumer law in the EU and the UK expects the customer to see this before ordering, which is why the row is marked **Recommended** in every region rather than required: the statutory warranty exists whether or not the store describes it.

::: tip
Keep it short and factual. A guarantee that promises more than the law requires becomes a contractual promise you have to honour.
:::

### Warranty per product

The text above is the shop-wide statement printed at checkout. Product pages take their warranty from **E-Commerce → Product → Shop-wide warranty (months)**, a month count you type in (`0` hides the line, any duration up to 1200 months is allowed). The product editor's compliance section overrides it per product and each variation can override the product; the **Additional information** tab lists every distinct duration used by the product and its variations.

## Price transparency

| Setting | What it does |
|---------|--------------|
| **Unit price** | Shows the price per kg, litre or square metre below the product price, calculated from the content amount and unit. Products sold by the piece never show it. |
| **Lowest price in the last 30 days** | Records price changes and shows the lowest price of the previous 30 days while a product is on sale (EU Omnibus). |

Both are product-level settings: enter the content amount and choose a unit in the product editor's compliance section. Variation-specific values can be set per variation.

## Product safety and traceability

The compliance section of the product editor holds the information product-safety rules ask for:

| Field | Purpose |
|-------|---------|
| **Manufacturer** and **Manufacturer Address** | Who made the product |
| **EU Responsible Person** and **EU Responsible Address** | Who is responsible inside the EU |
| **Country of Origin** | Two-letter country code |
| **Safety Warnings** | Warnings shown with the product |
| **Product Documents** | Manuals and instructions, either from the media library or external URLs; each entry can carry its own name |
| **Minimum age** | any age in years, e.g. `16+`, `18+`, `21+`, or no restriction |
| **Batch number** | Optional lot identifier |
| **Warranty** | Product warranty statement shown in the additional information tab; **Use global** inherits the E-Commerce default |

Products sold by weight or volume also take a content amount and unit for the unit price.

These values appear on the product page's **Additional information** tab. Products without any of them do not show the tab.

### Age-restricted products

- The product page shows an age gate. Once confirmed, that browser remembers the answer for that age limit.
- The cart warns that the order contains age-restricted items.
- Checkout requires a confirmation checkbox before the order can be placed.
- The confirmation timestamp is stored on the order and appears in the order confirmation email, the invoice and the admin order screen.

### Batch numbers

A batch number is copied to each order item when the order is placed, so the lot stays visible in **Orders** even if the product is edited later. On a variable product, each variation can carry its own batch number; leave the variation field empty to inherit the product's lot. The batch number is shown on the product page and on the admin order screen.

## Verified reviews

**E-Commerce → Product → Reviews → Only allow verified buyers to review** restricts logged-in reviewers to customers who bought the product and states this on the review form; it is a sub-option of **Users must be logged in to review**. Guest reviews are not blocked by it: when login is optional, a guest whose email matches an order gets the **Verified Purchase** badge instead. The EU Omnibus, the UK Digital Markets, Competition and Consumers Act and the US FTC review rule expect verified reviews with a clear disclosure.

## Data retention

The **Data Retention** sub-tab sets how long each data type is kept. The cleanup runs with the scheduled cron and does not depend on the feature being switched on, so old pageviews or consent records are still purged after analytics or the consent banner is turned off.

| Data | What happens |
|------|--------------|
| Pageviews | Deleted (default 90 days, minimum 1) |
| Consent log | Deleted (default 365 days, minimum 30) |
| Approved and pending comments | Author name, email, IP and website removed; the text stays in the thread |
| Spam and trashed comments | Deleted |
| Form submissions | Deleted |
| Abandoned carts | Records not touched within the window are deleted |
| Withdrawal requests | Deleted; keep at least the limitation period for consumer claims |

`0` keeps a data type indefinitely. Rows for a disabled module are hidden and their stored value is preserved. Orders and invoices are never deleted automatically; newsletter unsubscribe records stay as a suppression list. See [GDPR & Privacy](../system/gdpr#data-retention) for the full inventory.

## Cookie Consent

The accept / reject banner, its categories, the captcha gate and the consent log have their own page: [Cookie Consent](./consent). The switch here turns the banner on; everything else is configured there.

## Privacy and data rights

The sub-tab is called **Privacy & Data Rights**, not GDPR, because the same switches serve the European GDPR and the access, deletion and portability rights US state privacy laws grant. Nothing on the tab depends on the country profile you selected.

### User download and deletion

- **Enable users to download their own data**: When enabled, users see a "Download Data" option in their account settings.
- **Enable users to delete their own accounts**: When enabled, users see a "Delete My Account" option. The account and personal data will be anonymized.

### Administrative data export

Export all known data associated with an email address as JSON. Enter the email and click **Export JSON** to download. The export includes the profile and addresses, orders, the active subscription, comments, form submissions, consent records, withdrawal requests and the newsletter subscription.

The logged-in user's **Download Data** button uses the same scope. Orders are paginated, so no order is left out of the file.

### IP address privacy

**Settings → Legal & Compliance → Privacy & Data Rights → IP Collection Mode** controls how visitor IP addresses are stored in pageviews, comments, form submissions and withdrawal requests:

| Mode | What is stored |
|------|----------------|
| **Don't collect IP addresses** | Nothing |
| **Mask last octet** (default) | `192.168.1.***` |
| **Store full IP address** | The complete address |

Masking is the shipped default, so a fresh install satisfies the checklist item without any action. It keeps fraud and rate-limit checks usable without keeping a full address. GDPR's data-minimisation principle (Art. 5(1)(c)) expects the least data needed for the purpose: storing full addresses is allowed when you need them (for example for abuse investigation), but pair it with a short window under [Data Retention](#data-retention). US state laws do not require masking; the same minimisation logic still applies to what you collect.

The country profile lists **IP address privacy** as **recommended** in every region. When full addresses are stored on an EU, Germany/Austria or UK profile, **Open items** adds a warning that links straight to the setting.

::: tip WHERE THE SETTING LIVES
IP handling used to sit in its own **IP Privacy** sub-tab. The stored value is unchanged, so upgrading keeps your choice, and links or bookmarks that still point at the old sub-tab open **Privacy & Data Rights** instead.
:::

## US privacy opt-out

**Settings → Legal & Compliance → Cookie Consent → US Privacy Opt-Out** adds a **Do Not Sell or Share** action to the consent banner and honours Global Privacy Control signals. The country profile marks it as required for the United States and recommended for Canada. The full banner workflow is on [Cookie Consent](./consent).

::: tip SEE ALSO
- [E-Commerce](./ecommerce/) for refunds, the refund period and review settings.
- [Security](./security) for captcha provider keys.
- [Cookie Consent](./consent) for categories, banner text and the consent log.
- [Products](../ecommerce/products) for the full product editor.
- [Orders](../ecommerce/orders) for withdrawal declarations and order details.
:::

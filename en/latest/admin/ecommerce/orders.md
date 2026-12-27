# Orders

Manage your sales and customer fulfillment from the Orders panel.

## Order Status Workflow

Vale uses a standardized workflow for order management:
1. **Pending**: Order placed, waiting for payment.
2. **Processing**: Payment received, preparing for shipment.
3. **Shipped**: Order is on its way.
4. **Delivered**: Customer received the order.
5. **Cancelled**: Order stopped before completion.
6. **Refunded**: Money returned to the customer.

## Invoices & Receipts

- **PDF Invoices**: Generate professional PDF invoices for any order.
- **Auto-Email**: Automatically send invoices to customers upon successful payment.

### Issuing & Reissuing

Click **Issue Invoice** on the order detail page to freeze the current items, totals and tax into an invoice snapshot. The invoice page, the PDF download and the customer email all render from that snapshot. Clicking **Reissue Invoice** later stores a new version with the latest totals. Earlier versions stay preserved in the order's Activity Log, each with its own **View**, **PDF** and **Send** buttons.

The invoice sheet shows your site logo in the top-right corner when one is set under **[Settings](../settings/) → General → Site**, scaled down to a small mark so it never competes with the totals. The screen, the PDF download and the attached PDF use the same layout.

### Invoice Fields

Besides the items and totals, an invoice carries the fields a compliant commercial invoice needs:

- **Order Number** — the order's reference, printed next to the invoice number. It is random (for example `ORD-9F3A1C7E5B2D4A68`) rather than sequential, so nobody can read order volume off a reference or walk the list by guessing. Vale draws a new number when the value is already taken, so a store never ends up with two orders sharing one reference.
- **Delivery Date** — the date the goods were handed over. When no confirmed delivery date is recorded yet, the invoice falls back to the payment date (or the automatic date from the status change) and marks the value as estimated.
- **Tax Number** — your own tax number from **[Settings](../settings/) → [E-Commerce](../settings/ecommerce/) → Shop → Tax Number**. Leave it empty and the line is omitted.
- **VAT Breakdown** — when an order mixes VAT rates, the totals block lists net, VAT and gross per rate (including the VAT share of shipping). Single-rate orders keep the usual one-line summary.

### Language of Invoices and Emails

Invoices are legal documents, so they are always printed in the store's default frontend language (**Settings → General → Site → Default Site Language**), never in the admin panel language or the language the customer used at checkout. The invoice screen, the PDF download and the attached PDF therefore show the same document to every recipient, including the tax office. Customer emails — the email body and subject — stay in the order's language, so a customer who checked out in German receives a German email with the store-language invoice attached.

### GoBD Notes (Germany)

If you bill German customers, keep the GoBD bookkeeping principles in mind. Vale supports them as follows. The rest is your responsibility as the operator:

- **Immutability**: Finalized invoices cannot be silently changed or deleted. To correct an invoice, reissue it so the original stays on record. An order with an issued invoice cannot be deleted either; cancel it instead.
- **Audit Trails**: Every issue and reissue is logged with a timestamp and the admin name, including the full snapshot at issue time.
- **Retention**: Vale never deletes invoices on its own, but backups and long-term archiving are your responsibility. Include the database in your backup strategy.
- **Numbering**: the invoice number identifies one invoice once, which is what §14(4) no. 4 UStG asks for. A gap-free run is not required (UStAE 14.5 paragraph 10), and IHK guidance confirms that several number series and letter/digit mixes are allowed. Vale numbers invoices from the **Invoice number prefix** setting, so they are unique but not sequential, and a reissue takes a new number while recording the one it supersedes.

### E-Invoices (EN 16931)

Business customers in Germany must receive structured e-invoices, and issuing them becomes mandatory from 2027 (2028 for smaller businesses); cross-border EU business invoices follow from 2030. Turn the feature on under **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#e-invoices-en-16931) → Issue EN 16931 e-invoices**. See [E-invoices](../settings/compliance#e-invoices-en-16931) for the toggle and the invoice number prefix.

With the feature on, every issued invoice gets two more downloads next to **PDF**:

- **XML** — the XRechnung document (UBL 2.1, EN 16931), for portals and accounting systems that import invoices directly.
- **ZUGFeRD** — a single PDF/A-3B file that carries the same invoice data as an attachment, so one file works both as a readable PDF and as a machine-readable invoice.

The e-invoice is saved when the invoice is issued, so later changes to your settings or a Vale update never alter it. Changing the prefix later does not renumber anything that already exists.

## Business (B2B) Orders

Orders that carry a company name or a tax number are business orders. They are marked with a **B2B** badge next to the order number in the list and next to **Order Info** on the order detail page; hovering the badge shows the localized label.

Under **Order Info** you see the customer's company name and tax number. The tax number is labelled **VAT ID** for EU billing countries and **Tax ID** elsewhere. The same label is used on the invoice, the PDF and the order confirmation email, so a US customer never sees an EU VAT term.

The **All / Business order / Private order** dropdown above the order list filters by customer type. It is only shown while B2B sales are enabled under **[Settings](../settings/) → [E-Commerce](../settings/ecommerce/) → Shop → [Who do you sell to?](../settings/ecommerce/shop#b2b-sales-reverse-charge)** and the shop already has at least one business order.

## Refunds

When a customer asks for a refund, the order detail page shows a **Refund Request Review** card:

1. Check the **Refund Amount**. It starts at the order total; enter less for a partial refund.
2. Optionally add a note to the customer.
3. Click **Approve Request**, or **Reject Request** with a reason.

For online payments the money goes back through the payment provider the customer used. If the provider refuses, the order stays as it is and the reason appears at the top of the page. Bank transfers and other offline payments have to be paid back by you.

Download links of the order are paused while a request is open. They work again when you reject it.

**Subscription payments** made with Stripe or PayPal are refunded the same way. Vale refunds the payment that belongs to this order and cancels the membership; if it cannot find a matching payment, nothing is refunded and you see an error.

## Paid Orders On Hold

An order can be paid and still be **On Hold**. This happens when a customer pays an older, abandoned order whose coupon has been used up in the meantime. The order log then says that the coupon limit was exceeded. Decide yourself: complete the order at the discounted price, or refund it.

## Payment Links & Bank Transfer

On the order detail page, the **Payment Link** panel helps you recover unpaid orders. Its behavior depends on the order's payment method:

- **Online gateways** (Stripe, PayPal, Mollie, 2Checkout, Checkout.com): click **Generate Payment Link** to create a one-click `/pay/…` link that sends the customer back to the payment step. Regenerating invalidates the previous link.
- **Bank Transfer**: the panel becomes **Bank Transfer Instructions**. It shows your account details (bank, holder, IBAN, SWIFT, routing, branch) with copy buttons plus the transfer deadline calculated from the configured **max days**. Click **Generate Instruction Link** to create a link that opens an instructions page instead of an online payment.
- If bank transfer details are not configured yet, the panel shows a warning pointing you to **[Settings](../settings/) → [Payment](../settings/ecommerce/payment#payment) → Bank Transfer**.

### Customer Instructions Page

The bank transfer instructions page shows the order number, total, your account details, a payment reference and the deadline. The customer can click **I've Sent the Transfer** to notify you:

- The claim is added to the order timeline and you receive an email notification.
- The order status does **not** change automatically. Verify the incoming transfer in your bank account and update the order status manually.

### Sending by Email

In the **Send Email to Customer** panel, the relevant option adapts to the payment method:

- **Send Payment Link**: for online gateway orders; includes the payment link.
- **Send Bank Transfer Instructions**: for bank transfer orders; the email contains the account details inline plus the instructions link.

## Shipping & Tracking

### Updating Tracking Info

On the order detail page, use the **Shipping & Tracking** panel to record the carrier and tracking number. Select a carrier from the dropdown (or choose **Other** and paste the full tracking page URL directly into the tracking number field), then click **Save** or **Save & Notify** to email the customer.

### Adding Custom Carriers

If you frequently use a carrier that is not in the default list, you can add your own in **[Settings](../settings/) → [E-Commerce](../settings/ecommerce/) → [Shipping](../settings/ecommerce/shipping#shipping) → [Custom Tracking Carriers](../settings/ecommerce/shipping#custom-tracking-carriers)**. Each entry requires a name and a URL template containing `{tracking_number}` (for example, `https://acmecargo.com/track/{tracking_number}`). Once saved, custom carriers appear alongside built-in ones in the order tracking dropdown, sorted alphabetically.

### Copy Tracking URL

After entering a tracking number, the **Tracking URL (auto-generated)** field appears below. Click **Copy** to copy the link to your clipboard, then paste it into any messaging app or email.

### Delivery Date & Withdrawal Deadline

The **Delivery Date** field in the **Shipping & Tracking** panel records when the customer received the order. It is the starting point of the statutory withdrawal period, so fill it in on delivery rather than at shipment:

- Marking the order **Completed** fills the field with today's date when it is still empty and notes that the date is estimated. Treat it as a reminder to confirm the handover, not as proof that the parcel arrived: the panel says **Estimated from the order status** until you save the real date.
- Moving the order back out of **Completed** clears that automatic date again, so a mistaken click leaves no withdrawal period running. A date you saved yourself is never cleared this way — remove it with the empty field if it really was wrong.
- Saving a delivery date adds a **Delivery recorded on …** entry to the order timeline; an automatic date adds its own entry that asks you to confirm it.
- Withdrawal requests linked to the order get a **Withdrawal period** deadline of 14 days from that date. The delivery day itself does not count, the period runs until the end of the last day, and a last day on a weekend moves to the next Monday. Public holidays are not considered, so allow an extra working day there. Until a delivery date exists, the deadline is estimated from the payment date.
- Estimated deadlines — no delivery date yet, or only the automatic date from the status change — are marked **Estimated** and never mark a customer as **Late**. A declaration that arrives after a confirmed deadline is still recorded and flagged **Late**; nothing is refused at submission. Review those requests yourself; the 12-month long stop only runs from a confirmed delivery date.
- The withdrawal confirmation email prints an estimated deadline with **(estimated)** next to the date.
- Clear the field and save to remove a wrongly entered date.

### Save & Notify

- **Save**: Stores the carrier and tracking number without notifying the customer.
- **Save & Notify**: Stores the data and immediately sends a tracking update email to the customer. In Gmail, the email shows a shipment tracking card at the top of the message.


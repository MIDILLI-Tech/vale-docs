# Automations

Send a series of emails automatically, for example a welcome series after someone subscribes. You write the emails once; Vale sends each one at the right time.

::: warning CRON REQUIRED
Automations only send while scheduled tasks are running. If they are off, the Automations page shows a warning with a link to [Maintenance → Scheduled Tasks](../settings/maintenance#scheduled-tasks-cron).
:::

## Create an Automation

1. Go to **Newsletter → Automations** and click **New Automation**.
2. Give it a name and choose a **Trigger**.
3. Click **Add Step** for every email you want to send, and set how long to wait before each one.
4. Save, then switch the automation to **Active** in the list.

## Triggers

| Trigger | When it starts |
|---|---|
| **New subscriber confirms (double opt-in)** | A new subscriber confirms their email address. Optionally limit it to one form, or to subscribers who have any or all of the tags you enter. |
| **Tag is assigned to subscriber** | A form adds the tag you enter to a subscriber. Paid orders assign the tag `customer`, so use that tag to follow up on purchases. |
| **Manual enrollment only** | Never starts by itself. You choose who gets it, see [Enroll Subscribers by Hand](#enroll-subscribers-by-hand). |

When you add or import subscribers by hand, the **Enroll in automations** checkbox decides whether they start the *New subscriber* automations too.

A subscriber goes through the same automation only once.

## Enroll Subscribers by Hand

Create an automation with the trigger **Manual enrollment only**, add at least one step and set it to **Active**. Then go to **Newsletter → Subscribers**:

- **One subscriber**: open the subscriber with **Edit**, or add a new one, choose the automation under **Manual automation** and save.
- **Several subscribers**: tick them, click **Enroll in automation…** in the bar that appears, choose the automation and click **Enroll**.

Only active subscribers can be enrolled. Vale skips everyone else, as well as subscribers who went through the automation before, and tells you how many were skipped.

## Steps

Each step is one email:

- **Send after**: how long to wait — minutes, hours, days or weeks. The first step counts from the subscription, every later step from the previous one.
- **Subject** and **Email Body**: written in the block editor. [Placeholders](./newsletter#personalization-reference) such as the subscriber name work in both.
- **A/B Test Step**: send two versions of the email and choose what share of subscribers gets variant B.
- **Segmentation**: send the step only to subscribers who match, for example by number of orders, amount spent, days since the last purchase, or open and click rate. Everyone else skips this email and continues with the next step.

Use the arrows to change the order of the steps. **Step Stats** shows opens and clicks for each email; you can switch open and click tracking off per automation.

## Pause or Stop

- **Pause** stops new enrollments and holds back all pending emails. Activate the automation again to continue where it stopped.
- Subscribers who unsubscribe leave the automation automatically.
- **Clone** copies an automation with all its steps, a safe way to try out changes.
- **Delete** removes the automation; enrolled subscribers receive no further emails.

## Examples

### Welcome series
Trigger: *New subscriber confirms*
1. Send immediately: a welcome email
2. After 2 days: a "Getting Started" guide
3. After 5 days: a featured product or offer

### Follow-up after a purchase
Trigger: *Tag is assigned*, tag `customer`
1. After 1 day: a thank-you email
2. After 7 days: ask for a product review
3. After 14 days: a discount code, limited with **Segmentation** to customers with one order

::: tip SEE ALSO
- [Newsletter](./newsletter): subscribers, tags and one-off campaigns.
- [Mail Settings](../settings/mail): configure how emails are sent.
:::

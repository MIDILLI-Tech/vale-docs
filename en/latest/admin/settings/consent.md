# Cookie Consent

Turn a legal obligation into something visitors actually appreciate: a short, clear choice at the corner of the page, honest wording, and nothing loading behind their back.

The consent banner lives in **Settings → Legal & Compliance → Cookie Consent**. One switch turns it on for the whole site, and Vale handles the rest — recording decisions, gating your scripts, and keeping pages cached.

::: tip WHY IT MATTERS
Visitors in the EU, the UK and a growing number of US states must be able to say no to non-essential cookies as easily as they say yes. A banner that only offers **Accept** is not a choice, and scripts that load before the answer undo the banner entirely. Vale's consent module is built around those two rules.
:::

## What visitors see

- A panel in the **bottom-right corner** (full width on phones) so it never covers the page content.
- **Accept all**, **Reject optional**, **Settings** and **Save selection** — accepting and rejecting are equally easy to reach.
- A short explanation of what is loaded, written from the services that are actually switched on.
- A **Spam protection (captcha)** option when your forms use a provider captcha, so the visitor chooses whether that service may load. It starts selected; **Reject optional** or unticking it declines.
- A small **Cookie settings** button afterwards, so anyone can change or withdraw their choice at any time.

After a decision the page reloads. That is deliberate: Vale emits only the code the visitor allowed, instead of trying to patch scripts into the page afterwards.

## Turn it on

1. Open **Settings → Legal & Compliance → Cookie Consent**.
2. Tick **Enable Consent Banner**.
3. Choose the categories you want to offer (below).
4. Optionally replace the banner title and text with your own wording.
5. Save.

While the banner is off, the simple cookie notice from **General → Site → Cookies** is shown instead (if it is enabled). Its settings are hidden while the banner is on, so the two never compete.

## Categories

| Category | What it is for |
|---|---|
| **Necessary** | Always active, never shown as an option: sessions, cart, CSRF protection, your own first-party analytics. |
| **Spam protection (captcha)** | Lets a third-party captcha (reCAPTCHA, hCaptcha, Turnstile) load on the forms that use it. Offered only while the banner is on and a provider captcha is actually used (its keys must be saved too). |
| **Functional** | Preferences and convenience features (for example remembering a language or layout choice). |
| **Analytics** | Analytics services you added yourself. |
| **Marketing** | Advertising and remarketing tags, plus the comment systems that set their own cookies (Disqus, Facebook). |

Only categories that have something assigned to them are offered. If nothing on your site needs marketing, visitors are never asked about marketing — and the banner text does not mention it either.

The captcha category is not part of the category list: it is offered automatically when a provider captcha is actually used somewhere — a module setting, an enabled form builder form, or a `[newsletter_form captcha="…"]` shortcode in content — and that provider's site and secret keys are saved. Saved keys alone change nothing: a module that only selected the type, or keys nobody uses, leave the category out. The answer is cached with the data cache TTL and refreshed when content, forms or settings change. Adding or removing any other category is a policy change: bump **Consent Version** so every visitor is asked again.

## Which code is gated

- **Custom header and footer scripts** (Settings → Advanced → Custom Scripts) once you assign them a consent category.
- **Advertisement code** follows the marketing category.
- **Provider captchas** (reCAPTCHA, hCaptcha, Turnstile) wait for the spam protection category while the banner is on. Until the visitor accepts, forms show the local math question plus a hidden honeypot, or — with the fallback switched off — a consent-required notice with a **Cookie settings** button.
- **Embedded videos and pasted iframes** are never loaded until the visitor clicks them. YouTube embeds are served through `youtube-nocookie`, so even the click does not create tracking cookies.
- **Third-party comments** (Disqus, Giscus, Facebook) render a "Load comments" card instead of loading on page open. Nothing is requested from the provider until the visitor clicks. Disqus and Facebook also follow the marketing category while the banner is on: a visitor who rejects marketing gets a **Cookie settings** button instead. Giscus needs no category.

Scripts without a category still load before consent — the Custom Scripts screen flags them, so assign a category to each one you add.

::: warning STILL YOUR CALL
- Spam protection providers (reCAPTCHA, hCaptcha, Turnstile) wait for the **Spam protection (captcha)** category while the banner is on; nothing is requested from the provider before the visitor accepts. **Fallback Spam Protection to Honeypot or Math if the visitor does not consent** only decides what a declining visitor gets: with it on, the local math question plus a hidden honeypot; with it off (the default), those forms show a consent-required notice and cannot be submitted. While the banner itself is off, provider captchas load with the page and the simple cookie notice says so.
- A pre-selected option records a choice, but on its own it is not valid consent in the EU. Whether a security captcha counts as strictly necessary is a legal question for your adviser.
- Scripts injected by a plugin or your own theme code must be gated by that code; Vale can only gate what it renders.
- This screen records decisions. It does not create your privacy policy, terms or processing agreements — link them from **E-Commerce → Legal & Compliance**, where the country profile also lists the documents your region expects.
:::

## Banner title and text

Both fields are translatable when **Multi-Language Content** is on: switch language tabs in the field, and each language gets its own banner text.

Leave the text empty and Vale generates it from your active integrations — "only necessary cookies" when nothing else runs, one sentence per service when something does. The generated wording appears as the field's placeholder, so you see exactly what visitors will read before typing.

## US privacy (CCPA / CPRA)

Enable **US Privacy Opt-Out** to add a **Do Not Sell or Share My Personal Information** link to the banner. Clicking it keeps the visitor's other choices and switches marketing off.

With the same switch on, Vale honours the browser's **Global Privacy Control** signal: a visitor sending it is treated as opted out of sale/sharing, marketing stays off even after "Accept all", and the banner says so. GPC visitors receive their own cached page variant, so nothing marketing-related leaks from a shared cache.

## Version and log

- **Consent Version** — change it whenever the wording or the categories change. Every visitor is asked again, because the old decision no longer covers the new policy.
- **Consent Log Retention (days)** — configured in **[Legal & Compliance → Data Retention](./compliance#data-retention)**. Default 365, minimum 30; old rows are removed automatically by the scheduled cron.

The log stores the anonymous consent id from the visitor's cookie, the action (grant, update, revoke), the accepted categories, the policy version, the optional user id and the timestamp. No IP address, no user agent.

The decision itself lives in the first-party `vl_consent` cookie for 180 days. Clearing cookies or using a private window means the visitor is asked again. The retention sweep runs with the scheduled cron even if the banner is switched off later.

## Before you go live

- [ ] Banner enabled and the text reads correctly in every language you publish.
- [ ] Every custom script has a category assigned.
- [ ] You tested **Reject optional** on a private window and confirmed the scripts disappear.
- [ ] A form that uses a provider captcha shows the consent gate (math/honeypot or the consent-required notice) in a private window and loads the provider after **Accept all**.
- [ ] The Cookie settings button reopens the banner and a withdrawal removes the scripts again.
- [ ] A comment page shows the "Load comments" card first and loads the provider only after a click; with Disqus or Facebook selected, rejecting marketing keeps the comments unloaded.
- [ ] If you sell or share data with US visitors: **US Privacy Opt-Out** is on and the banner shows the Do Not Sell link.
- [ ] Your privacy policy explains what is stored and why. The page selected under **E-Commerce → Legal & Compliance → Privacy Policy Page** is linked from the banner.

::: tip SEE ALSO
- [Security](./security) — captcha provider keys.
- [Legal & Compliance](./compliance#privacy-and-data-rights) — data download, account deletion, IP handling and exports.
- [Advanced](./advanced) — custom scripts, webhooks and API tokens.
- [GDPR & Privacy](../system/gdpr) — data portability and erasure overview.
:::

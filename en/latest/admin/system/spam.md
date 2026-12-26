# Spam Prevention

Vale protects your forms and comments from automated spam out of the box, with no plugin needed. Start free with the built-in honeypot, math challenge, and per-IP rate limiting, and step up to privacy-friendly CAPTCHAs (Cloudflare Turnstile, hCaptcha) or reCAPTCHA only if you need them.

## Supported Providers

You can enable third-party CAPTCHA providers in **Settings > Discussion** (for comments) or within individual form settings.

::: tip THE LINK IS IN THE PANEL
Each provider card in **[Settings](../settings/) → [Security](../settings/security#captcha-api-keys)** links straight to the page where you create its keys. Open it from there, then paste the **Site Key** and **Secret Key** back into the same card.
:::

### Cloudflare Turnstile (Recommended)
A non-intrusive, privacy-friendly alternative to reCAPTCHA.
- **Configuration**: Enter the **Site Key** and **Secret Key** in **[Settings](../settings/) → [Security](../settings/security#captcha-api-keys)**.

### hCaptcha
A privacy-focused CAPTCHA service.
- **Configuration**: Enter the **Site Key** and **Secret Key** in **[Settings](../settings/) → [Security](../settings/security#captcha-api-keys)**.

### Google reCAPTCHA v3
- **Configuration**: Enter the **Site Key** and **Secret Key** in **[Settings](../settings/) → [Security](../settings/security#captcha-api-keys)**.

## Cookie Consent

Configure the banner in **[Settings](../settings/) → [Legal & Compliance](../settings/compliance#cookie-consent) → Cookie Consent**.

When the consent banner is on, a provider captcha (Turnstile, hCaptcha, reCAPTCHA) does not load until the visitor accepts **Spam protection (captcha)**. Until then, Vale shows the local math question plus a hidden honeypot, or — if **Fallback Spam Protection to Honeypot or Math if the visitor does not consent** is switched off — a notice that the form needs cookie consent, with a **Cookie settings** button. Both paths are validated on the server, so the challenge cannot be skipped by posting directly.

**Reject optional** declines the captcha too. A visitor who changes their mind can reopen **Cookie settings**, accept the category, and the provider loads after the page reloads. While the banner itself is off, captchas load with the form and the simple cookie notice discloses it.

::: tip
The captcha category is not in the category list: it is offered automatically when a provider captcha is actually used (a module setting, an enabled form builder form, or a newsletter shortcode) and its site and secret keys are saved.
:::

## Honeypot Protection
For all forms created via the Form Builder, you can enable a "Honeypot" field. This is a hidden field that bots typically fill out but humans cannot see. If the field is populated, the submission is silently ignored.

## Rate Limiting
Vale automatically limits the number of form submissions and login attempts per visitor. After 10 wrong passwords for one account, further attempts are refused for up to 15 minutes.

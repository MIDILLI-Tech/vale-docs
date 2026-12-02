# Security Settings

Manage the credentials Vale uses for spam protection. The tab has a single panel — **Captcha** — and saves independently.

## Captcha API Keys

Configure API credentials for captcha services. The actual captcha type selection is done per-section:

- **Discussion** tab, captcha for comments
- **E-Commerce → Product**: captcha for reviews
- **Registration** tab, captcha for login and registration
- **Form Editor**: captcha for custom forms
- **Newsletter form shortcode**: its `captcha` attribute in the content

The captcha panel lists these modules with direct links, so you can jump to the place where the type is chosen.

Saving both keys is required but not enough on its own: the **Spam protection (captcha)** category is offered only when a provider captcha is actually used (a module setting, an enabled form, or a newsletter shortcode) and both keys are saved.

Three services are supported, each with collapsible configuration. A test widget appears after saving a Site Key, click **Test this captcha** to verify that rendering and server-side verification both work.

::: tip THE LINK IS IN THE PANEL
Every provider card here links straight to the page where you create the keys, so you can create them, paste them back, and test without leaving the panel.
:::

### hCaptcha

| Field | Description |
|-------|-------------|
| **Site Key** | Issued by hCaptcha for your site |
| **Secret Key** | Issued by hCaptcha for your site |

### Google reCAPTCHA v3

| Field | Description |
|-------|-------------|
| **Site Key** | Issued by Google for your site |
| **Secret Key** | Issued by Google for your site |
| **Score Threshold** | Minimum score (0.0 to 1.0) required to pass. Default 0.5. Higher is stricter. |

### Cloudflare Turnstile

| Field | Description |
|-------|-------------|
| **Site Key** | Issued by Cloudflare for your site |
| **Secret Key** | Issued by Cloudflare for your site |

Each provider shows a green **Configured** badge when keys are saved, or a red warning if used but not configured.

::: tip SEE ALSO
- Configure captcha per-section in [Registration](./registration), [Discussion](./discussion), and [E-Commerce](./ecommerce/).
- [Legal & Compliance](./compliance#ip-address-privacy) — visitor IP handling, consent and retention.
- [GDPR & Privacy](../system/gdpr) overview.
:::

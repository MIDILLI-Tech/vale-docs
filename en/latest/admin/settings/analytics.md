# Analytics Settings

Track pageviews, referrers, browser, and device information. No cookies are required.

::: tip ANALYTICS TOGGLE
The **Enable analytics** global switch lives in **[Settings](./) → [General](./general) → [Features](./general#features)**. When disabled, no analytics data is collected.
:::

## Geolocation

Choose how to resolve visitor country and city from IP address:

| Mode | Description |
|------|-------------|
| **None** | No geolocation data |
| **Cloudflare header (CF-IPCountry, CF-IPCity)** | Uses the visitor location Cloudflare sends along. Choose this when your site runs behind Cloudflare. |
| **IP2Location LITE DB1 (Country)** | Free IP2Location country database. Auto-downloaded on first use. |
| **IP2Location LITE DB3 (Country + City)** | Free IP2Location city database. Downloaded manually; the panel links the account page and the download. |

::: warning NO COUNTRIES, OR ONLY ONE VISITOR?
If every visit has an empty country, or all visitors seem to share one IP address, your site runs behind Cloudflare or another proxy that Vale does not know yet. Forward the box below to whoever manages your hosting.
:::

::: tip FOR SYSADMINS
Add the address of the proxy directly in front of Vale to `TRUSTED_PROXIES`. That is not always Cloudflare: with Nginx, Traefik, CapRover or Docker in between, it is that proxy's address. If the whole site runs behind Cloudflare, also set `TRUST_CLOUDFLARE=1`. [Environment variables → Trusted proxies](../../developer/env#trusted-proxies) lists the value for each setup and how to verify it.
:::

::: tip CITY IS MISSING?
Cloudflare sends the country automatically, but the city only after you turn on its visitor location headers. Search the Cloudflare documentation for "visitor location headers". Without them Vale records the country only.
:::

### IP2Location Database

When IP2Location is selected, the panel shows:
- Database file status (found/not found) with file size
- **Download Database** / **Re-download** button for the country database
- A link to the free IP2Location account and the city database download (the city database is not downloaded automatically)
- Progress indicator during download

## Exclusions

- **Exclude admin users**: Do not track pageviews from logged-in admin/superadmin users. Enabled by default.
- **Exclude Paths**: One path per line. Use `*` as wildcard (e.g., `/admin/*` excludes all admin pages).

## Data Retention

Pageview retention is configured with the other retention windows in **[Legal & Compliance → Data Retention](./compliance#data-retention)**: pageview logs older than the chosen number of days are deleted by cron. Default: 90 days, minimum: 1 day. If cron is disabled, old rows stay in the database.

::: tip SEE ALSO
- [Legal & Compliance settings](./compliance#ip-address-privacy) for IP address collection mode.
:::
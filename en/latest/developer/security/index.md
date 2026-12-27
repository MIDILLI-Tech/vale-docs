# Security

Vale is designed with security as a top priority, implementing multiple layers of protection against common web vulnerabilities and infrastructure-level threats.

## Authentication & Session Security

- **CSRF Protection**: Every non-GET request (POST, PUT, DELETE) requires a valid per-session CSRF token. Handled automatically by `CsrfMiddleware`. Tokens rotate on each request.
- **Password Hashing**: bcrypt with cost factor 12.
- **Rate Limiting**: Critical endpoints (login, form submissions, API requests, password reset, cron endpoint) are rate-limited per IP using a **file-based rate limiter**, so no Redis or external dependency is required. In addition, repeated error responses (404/405) are counted per IP so scanners are throttled with HTTP 429 (see [Scanner & Bot Protection](#scanner-bot-protection)).
- **Per-account login limit**: `LoginUseCase` counts failed passwords per client IP **and** account (10 per 15 minutes). A successful login elsewhere does not reset it, so a valid account cannot be used to keep guessing another. Wrong second factors are counted per account. After 50 failed passwords for one account from all addresses together, every address gets 2 attempts instead of 10 until the 15 minutes have passed. The account itself is never locked, so nobody can lock out its owner.
- **Password Policy**: `PasswordPolicy` is the single rule set for registration, reset and profile changes: minimum length (default 8), at most 72 bytes (bcrypt ignores the rest), upper- and lowercase letter, digit and special character.
- **TOTP Replay Protection**: Each consumed TOTP timeslice is recorded per user (`users.totp_last_slice`); a captured code cannot be reused within its validity window. Recovery codes are consumed single-use and compared timing-safely.
- **Download Tokens**: Digital download grant tokens are stored only as SHA-256 hashes, so a database dump no longer yields usable download URLs.
- **Session Cookies**: `Secure`, `HttpOnly`, and `SameSite` flags are enabled by default (see [`SESSION_SECURE`](../env#session)).

## Encryption

Sensitive settings (API keys, SMTP passwords, OAuth credentials) are encrypted at rest using **XChaCha20-Poly1305** via libsodium before storage in the database. This ensures that even if the database is compromised, secrets remain protected and tamper-evident.

The encryption key is derived from `APP_KEY` in `.env`:

::: danger APP_KEY
If `APP_KEY` is lost, encrypted settings cannot be recovered. If it is compromised, your secrets are at risk. Keep it secret and back it up separately from the database.
:::

### Encrypted Settings

The following settings are encrypted in the database:

| Category | Settings |
|---|---|
| **Payment Gateways** | `stripe_secret_key`, `stripe_webhook_secret`, `paypal_client_secret`, `mollie_api_key`, `twocheckout_api_secret`, `twocheckout_secret_key`, `checkoutcom_secret_key`, `checkoutcom_webhook_secret` |
| **Mail Services** | `mailgun_secret_key`, `sendgrid_api_key`, `resend_api_key`, `unosend_api_key`, `mail_smtp_pass` |
| **SSO Providers** | All `sso_*_client_secret` values (Google, GitHub, etc.) |
| **2FA** | `users.two_factor_secret`, `users.two_factor_recovery_codes` |

### Encrypted PII (Addresses & Phone), opt-in

Customer-facing free-text address data is encrypted at rest **only when
`ENCRYPT_PII=true`** in `.env` (default is `false`). When enabled, the same
XChaCha20-Poly1305 scheme is used as for settings:

| Table | Field | Encrypted keys | Plaintext (kept for lookups & tax) |
|---|---|---|---|
| `orders` | `billing` | `first_name`, `last_name`, `phone`, `company`, `address`, `address_2`, `address_1` | `email`, `city`, `state`, `postcode`, `country` |
| `orders` | `shipping_address` | `first_name`, `last_name`, `phone`, `company`, `address`, `address_2`, `address_1` | `city`, `state`, `postcode`, `country` |
| `users` | `billing_address` | `first_name`, `last_name`, `phone`, `company`, `address_1`, `address_2` | `city`, `state`, `postcode`, `country` |
| `users` | `shipping_address` | `first_name`, `last_name`, `phone`, `company`, `address_1`, `address_2` | `city`, `state`, `postcode`, `country` |

- **Email is never encrypted**. It stays plaintext so unique constraints and
  `LOWER(billing) LIKE` order lookups continue to work.
- Location fields (`city`, `state`, `postcode`, `country`) stay plaintext so
  they render in admin/order views and feed country-based tax calculation.
- Encryption happens at the persistence boundary (repository/controller): the
  domain always holds plaintext, so admin searches and display work unmodified.
- **`ENCRYPT_PII=false`** stores these fields in plaintext (the default). Set it
  to `true` to opt in to encryption. This is an explicit choice. Enabling it
  means a lost/changed `APP_KEY` makes existing order/customer addresses
  permanently unreadable.
- **Switching between modes** is the operator's responsibility and is documented,
  not enforced:
  - `false` → `true`: existing plaintext rows are still readable (backward
    compatible) and are encrypted on the next save of that row.
  - `true` → `false`: existing encrypted rows are returned as ciphertext
    (`encrypted::v1::…`) until re-saved with `ENCRYPT_PII=true`. Only re-save
    rows while the flag is on and `APP_KEY` is unchanged.
- `php vale doctor` reports a **failure** when `ENCRYPT_PII=false` but encrypted
  addresses exist in the database.

### Key Loss Recovery

If `APP_KEY` is lost or changed:

1. Generate a new key: `php vale key:generate`
2. Update `APP_KEY` in `.env` manually
3. Re-enter all affected settings in the admin panel
4. Users with 2FA will need to set up again
5. **Encrypted order/customer addresses become permanently unreadable**. They
   cannot be re-entered from the CLI, so back up `APP_KEY` alongside any
   database export that contains order addresses. This only matters when
   `ENCRYPT_PII=true`; settings (gateways, mail, SSO, 2FA) are always encrypted
   regardless of the flag.

For detailed recovery steps, see [Troubleshooting: Lost APP_KEY](../../admin/system/troubleshooting#lost-or-changed-app-key).

### Integrity Checks

The `php vale doctor` command validates encrypted settings integrity by attempting to decrypt each encrypted value. Corrupted settings are reported as failures, helping you identify which settings need to be re-entered.

## Role-Based Access Control (RBAC)

Vale ships a database-driven permission system built on four tables: `roles`, `permissions`, `user_roles` and `role_permissions` (both pivots use `UNIQUE` keys and cascading foreign keys). Permission slugs follow `<module>.<action>` notation, e.g. `posts.edit_others`, `orders.delete`, `system.cache`, `roles.manage`.

### How a Request Is Authorized

The admin route stack applies three middleware layers in order:

1. **AuthMiddleware**: verifies the session and exposes `user_role`, `user_permissions` (a snapshot of all slugs granted via any of the user's roles) as request attributes.
2. **AdminMiddleware**: blocks roles with no panel access (`subscriber`) from `/admin`.
3. **PermissionMiddleware**: enforces per-route permissions.

Only the `super_admin` role bypasses permission checks. The `admin` role is seeded with every permission but its capabilities live in the database and can be revoked from Users → Roles. The middleware will honour that immediately for new sessions.

### Privilege Escalation Guards

`users.create`, `users.edit` and `roles.manage` cannot be used to gain further permissions. Every role except `super_admin` is limited to what the acting user holds:

- **Assigning a role** requires every permission of that role, or having that same role. `admin` can only be assigned by `admin` and `super_admin`, and `super_admin` only by `super_admin`.
- **Changing the password, email address, 2FA or role** of another account, or deactivating it, requires the right to assign every role that account has.
- **Creating, editing or deleting a role** only works for permissions that the acting user holds: they cannot be added and cannot be taken away. Other permissions already on the role are kept.
- **Importing users** (**Settings → Maintenance**) follows the same rule. A role the acting user may not assign becomes `subscriber` and the result shows a warning. The CLI import is not limited.
- **Comments** follow the rights on their entry: without `posts.edit_others` (or `cpt.<slug>.edit`) a user moderates only comments under their own entries. Comments on pages need `pages.edit`, product reviews need `products.edit`.
- **Overwriting an uploaded file** of somebody else (Conflict Mode *Overwrite*) needs `media.delete`. Without it, the upload is saved under a new name.

### Guarding Routes

Permissions are attached to route groups in `routes/admin.php`. Any group accepts an array of slugs; holding **at least one** grants access:

```php
use ValeApp\App\Middleware\PermissionMiddleware;

$group->group('', function (RouteCollectorProxy $g): void {
    $g->get('/orders', [OrderController::class, 'index']);
    $g->get('/orders/{id:[0-9]+}', [OrderController::class, 'show']);
})->add(new PermissionMiddleware($session, ['orders.list']));
```

Conventions used by the core routes:

| Area | Read | Write | Delete |
|---|---|---|---|
| Users | `users.list` | `users.create` / `users.edit` | `users.delete` |
| Roles | None | `roles.manage` | `roles.manage` |
| Orders | `orders.list` | `orders.edit` | `orders.delete` |
| Products | `products.list` | `products.create` / `products.edit` | `products.delete` |
| Forms | None | `forms.manage` | `forms.manage` |
| Newsletter | None | `newsletter.manage` | `newsletter.manage` |
| Content types | `settings.view` | `settings.edit` | `settings.edit` |
| Menus | `settings.view` | `settings.edit` | `settings.edit` |
| Settings & system config | `settings.view` | `settings.edit` | None |
| Mail logs, personal-data and site exports | `settings.edit` | `settings.edit` | `settings.edit` |
| Cache/maintenance/cron | None | `system.cache` | None |
| Themes & appearance | None | `system.themes` | None |

List, create, edit and delete routes are guarded separately, so a role with only `products.edit` cannot delete. Bulk endpoints check the permission of the chosen action per request.

When adding a new admin section, register it inside a guarded group rather than relying on panel access alone. Every non-dashboard route must carry its own permission check.

### Custom Content Type Permissions

Creating or cloning a content type calls `RoleRepositoryInterface::ensureContentTypePermissions()`, which seeds five slugs (`cpt.{slug}.list|create|edit|delete|publish`) and grants them to `super_admin` **and** `admin`. Renaming or deleting a content type renames/removes its permissions with portable, parameter-bound SQL.

### Session Snapshot & Invalidation

Permission checks read the session snapshot written at login (`LoginUseCase` → `findPermissionSlugsForUser()`), so no per-request DB joins are needed. To keep this safe, every authorisation-relevant change bumps `users.session_version`:

- Role or password change on a user
- Deactivation/anonymization
- Permission edits on a role (`RoleController::update()`)
- Custom role deletion

`FlashMiddleware` compares the stored version against the database on each request and destroys stale sessions automatically. If you add a new way to modify users or roles, call `$user->incrementSessionVersion()` or `UserRepositoryInterface::incrementSessionVersionForRole()` accordingly.

### Primary Role Resolution

A user may hold several roles; the session's single `user_role` attribute is derived once via `User::resolvePrimaryRole()` which prefers `super_admin`, then `admin`, then falls back to the first assigned role (or `subscriber`). Use this helper instead of hand-rolled priority checks so all entry points behave identically.

### Analytics Admin Exclusion

With the *Exclude admins from analytics* setting enabled, `PageviewMiddleware` skips tracking for logged-in users holding the `admin` or `super_admin` role. The lookup is wrapped defensively. If the schema is unavailable the visit is counted rather than erroring.

### Templates

Twig templates receive `user_role` and `user_permissions` globals (populated by `FlashMiddleware`). Gate UI elements like this:

```twig
{% if 'roles.manage' in user_permissions %}
    <a href="{{ url('/admin/roles') }}">{{ __('Roles') }}</a>
{% endif %}
```

The admin sidebar is filtered automatically: nav entries declare a `permission` key in `config/admin-nav.php` and hidden items never reach the template.

::: tip SEE ALSO
- [Users & Roles](../../admin/users): end-user documentation.
- [Hooks](../hooks): e.g. `user.registered` fires after account creation.
:::

## Inbound Payment Webhooks

Webhook verification is **fail-closed**: notifications without a verifiable signature are rejected and never trusted, even when processing would otherwise succeed.

| Gateway | Verification |
|---|---|
| Stripe | HMAC-SHA256 over the raw body (`Stripe-Signature`), 300 s timestamp tolerance, timing-safe comparison |
| Checkout.com | HMAC-SHA256 (base64) via `cko-signature`, which is required; requests without the header are rejected |
| 2Checkout | INS Secret Word hash, which is required; a missing or mismatched hash is rejected |
| PayPal | `POST /v1/notifications/verify-webhook-signature` using `paypal_webhook_id`; requires all five `Paypal-Transmission-*` / auth headers |

Configure each gateway's webhook secret in **Settings → E-commerce → Payment**. For PayPal, copy the webhook ID from the PayPal developer dashboard into the new **Webhook ID** field. Subscription webhooks are ignored until it is set.

## SSO Account Linking

SSO providers only auto-link to an existing local account when they attest the email address is verified (e.g., Google's `email_verified`, GitHub's verified primary email from `/user/emails`). Unverified provider emails can create new accounts but never silently attach to an existing one. That prevents account takeover through unverified email claims.

If the existing account never confirmed its address, linking replaces its password and ends its sessions, because the person who registered it may not own the address. An enabled second factor stays in place. A new account created with an unverified provider email works at once, but its address counts as unconfirmed until the owner opens the verification link.

Data that is found only by email address needs a confirmed address: guest comments, form entries and withdrawal requests in the personal data export, and membership coupons limited to certain addresses.

## Update Integrity

Every update package is verified with **Ed25519 digital signatures** before being applied. The verification chain:

1. Vale downloads the release manifest from the official update server.
2. The manifest contains the SHA-256 hash and Ed25519 signature for each release.
3. The downloaded package is verified against both the hash and the signature.
4. If either check fails, the update is rejected and the site remains on the current version.

The update process also creates an **automatic backup** before applying changes. If any migration step fails, an **automatic rollback** is triggered to restore the previous stable state.

## SQL Injection Prevention

All database interactions use **prepared statements via Doctrine DBAL**. Raw SQL is never constructed from user input.

## XSS Prevention

- **Twig auto-escaping**: All template variables are HTML-escaped by default. Raw output requires explicit `|raw` filter.
- **Editor HTML**: Page, post, product and plan texts are printed as HTML. Only users with `settings.edit` (and super admins) can store scripts. For everybody else, `HtmlSanitizer` removes scripts, event handlers, Alpine attributes, forms and `javascript:` links on save. Text that was already stored and is not changed stays as it is. Controllers that save such a field use `UnfilteredHtmlTrait`.
- **Content Security Policy**: Automatically sent by `SecurityHeadersMiddleware` on every response. Configured for Alpine.js compatibility (`unsafe-eval` + `unsafe-inline`). When building custom themes or plugins that load external scripts/styles, extend the CSP rules accordingly.

## CSV Export Escaping

Admin and CLI exports write comma-separated files that operators open in
Excel, LibreOffice or Numbers. A cell whose value starts with `=`, `+`, `-`, `@`,
a tab or a carriage return is treated as a formula by those programs, so a
customer name, product title or form answer could run `=HYPERLINK(...)` or a DDE
payload on the operator's machine. The payload never executes in the browser; it
travels through the database and fires when the file is opened, which makes this a
second-order risk rather than a request-time one.

Every CSV writer passes its cells through `vl_csv_escape()` (`app/helpers.php`):

```php
fputcsv($stream, array_map(vl_csv_escape(...), $row), ',', '"', '\');
```

The helper prefixes a single quote when the first non-whitespace character is
`=`, `+`, `@`, tab, CR or LF, or a `-` that is not part of a number. Real numbers
keep their sign (`-12.50` stays `-12.50`), so prices and totals are not mangled.
Stored values are untouched; only the exported cell is neutralised, and the
receiving spreadsheet shows the value as text.

Covered today:

| Export | Entry point |
|---|---|
| Products (single, bulk, template) | `ProductController::writeCsvRow()` |
| Form submissions | `FormController` submissions export |
| Newsletter subscribers | `NewsletterController` subscribers export |
| Products (CLI) | `php vale export:products` |
| Idealo feed | `IdealoFeedService` |

When adding an export, wrap **every** cell — including values that look trusted,
such as a product name or an order field — and JSON-encode arrays and objects
before escaping:

```php
$line[] = vl_csv_escape((string) json_encode($value, JSON_UNESCAPED_UNICODE));
```

Do not hand-roll the prefix check in a new controller. A list that misses LF or
that treats `-12.50` as a formula is exactly the drift the shared helper
prevents.

## File Upload Security

- **MIME Validation**: Files are validated against a strict allowlist of MIME types. File extension alone is never trusted.
- **Single-Source File Type Catalog**: Uploadable types live in one place: `config/reference-data.php` → `media_file_types` (extension + accepted content detections). `config/media.php` derives `allowed_extensions` / `allowed_mime_types` from that catalog, and `MediaUploadService` + `MediaScanService` share it for the extension ↔ MIME consistency check. Formats libmagic detects inconsistently (rar versions, tar, OOXML zip containers) list every accepted detection, so a valid file is never rejected for a detection variance. Adding a type means one line in the catalog (plus `media_serve_types` for its Content-Type); `text/html` must never be added, because uploads are served from the same origin.
- **Hard Extension Blocklist**: Executable and server-side extensions (`php`, `phtml`, `phar`, `htaccess`, `ini`, `exe`, `sh`, `cgi`, `jsp`, `shtml`, …) are rejected by `MediaFileTypes::BLOCKED_EXTENSIONS` in code, so a misconfigured catalog or settings value cannot re-enable them. Double extensions (`file.php.jpg`) are rejected separately.
- **Zero-Byte Rejection**: Empty files are rejected at the upload boundary.
- **Image Bomb Protection**: Images are checked for pixel area and memory footprint before being loaded into GD/Imagick, preventing memory exhaustion attacks.
- **EXIF Stripping**: GPS coordinates and camera metadata are automatically removed from uploaded images.
- **SVG Hardening**: SVG files are sanitised with a strict tag and attribute allowlist before storage, preventing XSS via inline scripts, event handlers, or `<use>` references to external resources.
- **Upload Serving Hardening**: Uploads are served as static files by the web server (Apache/nginx) without entering the app, so sniffing protection is configured at that layer: `X-Content-Type-Options: nosniff` plus a binary `default_type` for unknown extensions. Docker images map `/uploads/` to `storage/uploads/` with an `Alias`/`alias` directive and refuse executable or markup extensions there. Non-Docker installs either symlink `public/uploads` to `storage/uploads` (served directly by the web server) or reach the media through `bootstrap/serve-upload.php`, shared by both front controllers: it applies the same headers and Content-Types from `media_serve_types`, sends unknown extensions as `application/octet-stream`, and refuses the same executable/markup extensions, so a file dropped into `storage/uploads` by hand cannot be executed or rendered. Hidden files and directories (such as `.env` or a `.git/` folder) are refused on every path as well, backed by Apache `FilesMatch`/`DirectoryMatch` rules in the Docker vhost plus a hidden-segment rewrite rule in the project-root `.htaccess`, a dedicated dotfile location in the nginx config, and a basename check inside the shared helper. Files under a hidden path are configuration by convention, not media.

## Scanner & Bot Protection

Internet-wide scanners constantly probe for WordPress installs (`xmlrpc.php`, `wp-login.php`, `wp-admin/`), exposed secrets (`.env`, `.git/`), and vulnerable PHP entry points. Vale handles them at two layers, **both outside the error middleware** so they never touch routing, sessions, the database, or the log:

### 1. Probe blocking (`ProbeBlockMiddleware`)

Known scanner paths are answered with a bare, uncacheable `404` (empty body) before the request enters the app stack: no exception stack trace, no log noise:

| Category | Examples |
|---|---|
| WordPress probes | `xmlrpc.php`, `wp-login.php`, `wp-cron.php`, `wp-admin/`, `wp-content/`, `wlwmanifest.xml`, `readme.html` |
| Secret files | `.env`, `.env.bak`, `.env.local`, `.git/`, `.svn/`, `.aws/`, `composer.json`, `composer.lock`, `id_rsa` |
| Phantom scripts | Any `*.php` / `*.phtml` / `*.phar` path that does not exist at the web root (`index.php`, `install.php`, `router.php` are whitelisted; Apache serves existing files directly) |
| Framework/IoT probes | `cgi-bin/`, `boaform/`, `actuator/`, `server-status`, `web.config`, `phpinfo.php` |
| App internals | `storage/`, `vendor/` |

**Never blocked:** `.well-known/acme-challenge/*`, because certbot ACME renewals depend on it.

### 2. Error-response throttling (`ProbeRateLimitMiddleware`)

Responses with status `404`, `405`, `406`, `414`, or `415` consume a per-IP budget of [`RATE_LIMIT_PROBE`](../env#rate-limiting) requests per [`RATE_LIMIT_PROBE_WINDOW`](../env#rate-limiting) seconds (defaults: 60 per 600 s). Once exhausted:

- Every further request from that IP gets an immediate `429` with `Retry-After` **before** entering the middleware stack: no stack, no logs.
- Only error responses count, so a normal visitor who views hundreds of pages never consumes the budget.
- **Requests carrying a `vl_session` cookie are exempt**. A logged-in admin or member can never be locked out by background requests fired from editor/admin screens.
- The lockout lives in the same file-based limiter as login/form/API limits (`storage/cache/ratelimit/`).

Tune or disable via `.env`:

```bash
RATE_LIMIT_PROBE=60          # error responses per window before throttling
RATE_LIMIT_PROBE_WINDOW=600  # window / lockout in seconds
```

::: tip Behind a reverse proxy
Both layers key on the client IP resolved by [`TRUSTED_PROXIES`](#proxy-trusted-proxies). Set it when Vale runs behind Cloudflare/Nginx/Traefik, otherwise all visitors share the proxy's IP and a single throttled client affects everyone.
:::

## Security Headers

Vale sends these HTTP security headers on every response via `SecurityHeadersMiddleware`:

| Header | Value | Notes |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'nonce-…' 'unsafe-eval' <captcha> <stripe>; script-src-attr 'unsafe-inline'; …; frame-src 'self' <embeds> <captcha> <stripe>; form-action 'self' <app origin> <gateway checkout origins>` | `unsafe-eval` is required for Alpine.js expression evaluation; `script-src-attr 'unsafe-inline'` allows inline `onclick`-style handlers; the captcha, embed and payment origins come from `config/reference-data.php` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Sent only when the request is over HTTPS (direct or via `X-Forwarded-Proto`) |
| `X-Frame-Options` | `SAMEORIGIN` | Prevents clickjacking |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type sniffing |
| `X-XSS-Protection` | `1; mode=block` | Legacy XSS filter (modern browsers rely on CSP) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits referrer information |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables sensitive browser APIs |

::: tip Developer Note
The CSP includes `https:` in `script-src` and `style-src`, allowing any HTTPS origin. When adding third-party CDN scripts or styles in custom themes/plugins, they will pass this rule. For tighter security, replace `https:` with specific domains (e.g. `https://cdn.jsdelivr.net`) once the set of external sources is finalised.
:::

::: warning Payment handoffs need a `form-action` entry
Checkout submits a form to Vale, and the response is a `302` redirect to the provider hosted page. Browsers apply `form-action` to that redirect hop, so the provider checkout origin must be listed in `payment_api.<provider>.checkout_src` in `config/reference-data.php` — Stripe: `https://checkout.stripe.com`, PayPal: `https://www.paypal.com https://www.sandbox.paypal.com`. A missing entry blocks the shopper submit with "Sending form data to … violates … form-action" in the console.
:::


### Proxy & Trusted Proxies

When Vale runs behind a reverse proxy (Cloudflare, Nginx, Traefik, etc.), the client IP seen by the rate limiter may be the proxy's IP instead of the visitor's. Set the [`TRUSTED_PROXIES`](../env#trusted-proxies) environment variable to enable `CF-Connecting-IP` / `X-Forwarded-For` inspection. It must contain the **immediate** proxy's address as PHP sees it (`REMOTE_ADDR`) — behind an intermediate proxy (Nginx, Traefik, CapRover, Docker) Cloudflare's ranges alone are not enough. See the [proxy chain examples](../env#trusted-proxies).

## Web Server & Document Root Protection

Sensitive files (`.env`, the SQLite database inside `storage/`, and application source code) must never be publicly accessible. How you protect them depends on your web server configuration.

### 1. Recommended: Point the Document Root to `public/`

Always set the web root to the project's `public/` directory, e.g. `root /var/www/vale/public;` (Nginx) or `DocumentRoot /var/www/vale/public` (Apache). This keeps `.env`, `storage/`, and the core code physically outside the web-accessible directory, preventing external access by default.

### 2. Nginx Fallback (Root/Subdirectory Panel Mode)

If your hosting panel forces the web root to the main project folder instead of `public/`, paste the deny rules from the root `nginx.conf` template into your server block:

```nginx
# Block hidden files (.env, .git, etc.)
location ~ /\. {
    deny all;
}

# Block access to sensitive files
location ~ ^/(composer\.(json|lock)|phinx\.php)$ {
    deny all;
}

# Block direct access to sensitive directories
location ~ ^/(app|bootstrap|config|database|routes|src|storage|vendor|resources)(/|$) {
    deny all;
}
```

### 3. Apache Fallback (Root/Subdirectory Panel Mode)

The root `.htaccess` file already blocks access to `.env`, `storage/`, and other sensitive folders, but only if `AllowOverride All` is enabled in the virtual host, so the `.htaccess` rules are actually loaded and respected.

### Verifying Your Setup

After installation, confirm that sensitive files are not exposed:

```bash
curl -I https://yourdomain.com/.env
```

If you use SQLite, also try `https://yourdomain.com/storage/database.sqlite`.

- **Secure**: `403 Forbidden` or `404 Not Found`: the browser must never download or display the file.
- **Insecure**: `200 OK` and the file contents are readable. Fix the document root, load the Nginx deny rules, or enable `AllowOverride All` in Apache.

::: tip DOCKER
Docker deployments: the official images already point the document root to `public/`, so this check is not required.
:::

## Page Cache Security

The full-page HTML cache automatically bypasses for:
- Authenticated users (to prevent serving cached personal data to others)
- Requests with active flash messages (e.g., "Added to cart")
- POST requests

This ensures performance optimisations never serve stale or personalised content to the wrong visitor.

## Emergency Plugin Shutdown

Plugins run inside the application, so a compromised or badly broken plugin is
an incident, not a routine deactivation. Two brakes stop **all** plugin code —
regular plugins and always-on mu-plugins — before any plugin file is included:

| Brake | How | Scope |
|---|---|---|
| Marker file | `touch content/plugins/.disabled` | Survives requests and restarts; remove the file to re-enable |
| Environment variable | `DISABLE_PLUGINS=1` | Applies to the process; unset it to re-enable |

```bash
touch content/plugins/.disabled          # every plugin off
rm content/plugins/.disabled             # back to normal
DISABLE_PLUGINS=1 php vale plugin:list   # one command with plugins off
```

Activation state and settings are kept, so removing the brake restores exactly
the previous set — nothing is deleted. The marker is checked before any plugin
is loaded, which is what makes it usable when a plugin is the thing breaking
the admin panel.

Use it when a plugin is suspected of being exploited, when an attack is coming
through plugin code, or when the panel cannot be opened at all. Once the site
is stable, review that plugin's declared capabilities (`env`, `network`,
`filesystem_write`, `code_execution`) and rotate any secret it could read.
See [Admin: Plugins](../../admin/system/plugins#all-plugins-switched-off) and
[CLI: Plugins](../../admin/system/cli/plugins#plugin-disable) for the panel and command
equivalents.

## Secret Scanning

Vale uses [gitleaks](https://github.com/gitleaks/gitleaks) to prevent secrets and sensitive data from being committed to the repository. The scan runs automatically as a **git pre-commit hook** on every commit.

### How it works

1. **Pre-commit hook** (`.githooks/pre-commit`) runs `gitleaks protect --staged` before each commit.
2. Gitleaks scans only the staged changes (fast, typically under 100ms).
3. If a secret is found, the commit is blocked with details about the detected pattern.
4. Additionally, forbidden file extensions (`.env`, `.pem`, `.key`, `.p12`, `.pfx`, `id_rsa`, `id_ed25519`) are checked independently.

### Configuration

The scanning rules are defined in `.gitleaks.toml` at the project root:

**Built-in rules**: gitleaks ships with 100+ patterns for common services (AWS, GitHub, Stripe, OpenAI, etc.). These are enabled by default.

**Custom rules**: Vale adds project-specific patterns:

| Rule | Pattern |
|---|---|
| `vale-ed25519-private-key` | `UPDATE_PRIVATE_KEY_ED25519=...` |
| `vale-gpg-private-key` | `UPDATE_PRIVATE_KEY_GPG=...` |
| `vale-pem-private-key` | `BEGIN ... PRIVATE KEY` |
| `vale-app-key` | `APP_KEY=...` |
| `vale-db-password` | `DB_PASS=...` |
| `vale-generic-secret-assignment` | `SECRET_KEY=`, `API_KEY=`, `PASSWORD=`, etc. |

### Allowlist

These paths are excluded from scanning:

- `.env.example`: may contain key *names* (but not values)
- `generate-keypair.php`, `prepare-release.php`, `sign-release.php`: contain key generation logic
- `.gitleaks.toml`, `.githooks/pre-commit`: the scan configuration itself
- `vendor/`, `node_modules/`, `storage/cache/`, `storage/logs/`

### Installation

On a fresh clone, install the hook once:

```bash
git config core.hooksPath .githooks
```

Install gitleaks via [scoop](https://scoop.sh/) (Windows), [brew](https://brew.sh/) (macOS), or [go install](https://github.com/gitleaks/gitleaks#install):

```bash
# Windows
scoop install gitleaks

# macOS
brew install gitleaks
```

### Emergency bypass

If you need to commit a file that triggers a false positive (e.g., removing an old secret):

```bash
git commit --no-verify
```

This bypasses all pre-commit checks. Use sparingly and only when you have verified the content is safe.

## Security Audit Skill (Optional)

Core contributors can run an optional, third-party audit workflow locally using Cloudflare's [security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT licensed). It is **not bundled** with Vale, is not part of any release package, and never runs in CI. It only documents how to audit a working copy on your own machine.

### Installation (global, once per machine)

```bash
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit --global
```

Requires Node.js and a coding agent that supports parallel helpers (for example Claude Code or OpenCode). The install is per machine and writes nothing into the Vale checkout.

### Usage

Start your agent inside the Vale checkout, then ask naturally:

> "security audit this codebase"
> "find security vulnerabilities in ./src"

A direct audit request runs the full multi-phase review and writes machine-readable findings. A single focused question answers in guidance mode without report files. When no output folder is given, reports default to `~/security-audit-skill/<project>/run-<N>`. That path is outside the repository. Only point it at an ignored folder if you want files inside the working copy.

### Notes for Vale checkouts

- Findings that the skill cannot confirm stay marked `needs_validation`. Treat them as leads to verify by hand, not as confirmed bugs.
- The skill ships zero-dependency Node check scripts, so the Node version in [Prerequisites](../prerequisites) is enough.
- Vale's own gates still apply before any fix is committed: the gitleaks pre-commit hook, `composer lint` / `composer cs`, and PHPUnit with both database drivers (see [Testing](../testing/)).

::: tip SEE ALSO
- [Updates & Backups](../../admin/system/updates): backup and rollback procedures.
- [Environment Variables](../env): `APP_KEY` and security-related configuration.
- [Agent Skills](../agent-skills): Vale's bundled `vale-*` workflow skills.
:::

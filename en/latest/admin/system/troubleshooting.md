# Troubleshooting

Find solutions to common issues encountered while setting up or running Vale.

::: tip CLI REFERENCE
Every command shown on this page is documented in the [CLI reference](./cli):
`doctor` under [Health](./cli/maintenance#doctor), `key:generate` under
[Security](./cli/maintenance#key-generate).
:::

## Installation Issues

### 404 Not Found on all pages

::: tip FOR SYSADMINS
This is a web-server rewrite issue. On Apache ensure rewrites are enabled and the `public/.htaccess` is active; on Nginx check the `try_files` setup (see [Deployment Guide](../../developer/deployment/)). Forward this to your host if you don't manage the server.
:::

### Blank Screen or 500 Error
- The error page shows a **Reference ID**. Note it down and send it to your host or support together with the time of the error; it leads them to the matching log entry.
- If the error started after an update, restore the automatic backup (see [Rollback](./updates#rollback)).
- If it started after enabling a plugin, see [All plugins switched off](./plugins#all-plugins-switched-off).

::: tip FOR SYSADMINS
Check the PHP/server error log (on Docker: the container logs) and make sure `storage/` and its subfolders are writable by the web server. Set `APP_DEBUG=true` in `.env` to see the detailed error message. Debug mode also writes unhandled exceptions with stack traces to `storage/logs/errors.log`; errors are always sent to the server log as well.
:::

### Site shows "APP_URL must be set to an absolute URL"

Vale does not know the address of your site yet and stops until it is set. Forward the box below to whoever manages your hosting.

::: tip FOR SYSADMINS
Vale never derives its base URL from the request, which keeps password-reset, payment and newsletter links pointing at the real domain.

- Add `APP_URL` to your `.env` file (or the container environment) as a full address: `APP_URL=https://example.com`.
- Include the subfolder when Vale is installed in one: `APP_URL=https://example.com/cms`; a trailing slash is removed automatically.
- Restart the container after changing a Docker environment variable.
- Confirm with the [health check](./cli/maintenance#doctor), which reports `APP_URL configured`.
:::

### Database Connection Failed
Vale cannot reach its database. This is almost always a hosting problem, so contact your host first.

::: tip FOR SYSADMINS
Verify the database credentials in `.env`, and check that the database server is running and the user may access the database.
:::

## System Health Check

If you have command-line access to the server (or are running Docker), use the built-in health check to diagnose common issues. Run it from the terminal or inside the container as shown under [CLI Commands → `doctor`](./cli/maintenance#doctor).

Any failed check indicates a problem that blocks the application; fix those first (see [CLI Commands](./cli) for details).

## Email Issues

### Emails not being sent
- Go to **[Settings](../settings/) → [Mail](../settings/mail#test-email)** and use the **Test Configuration** button.
- If using SMTP, verify your host, port, and encryption settings.
- If using a service like Mailgun or SendGrid, ensure your API keys are correct.
- Check the **Mail Logs** tab for any recorded errors.

## Content & Media

### Images not appearing
- Open **Media** and check that the file is still there. If it is missing, upload it again.
- If the file is there but does not show on the site, clear the cache (see below).
- If no image loads at all, forward the box below to your host.

::: tip FOR SYSADMINS
- Make sure `storage/uploads/` is writable and accessible.
- If images return 404, the web server is not serving `/uploads/`. Keep the `.htaccess` that ships with Vale in place (Apache) or apply the equivalent rules on nginx; see [Web Server Protection](../../developer/security/#web-server-document-root-protection).
- Thumbnails need the PHP `GD` extension.
:::

### Changes not appearing on the site
- Visitors see saved copies of your pages, so a change can take a few minutes. To see it right away, clear the cache under **[Settings](../settings/) → [Maintenance](../settings/maintenance#cache)**.

## Stale Admin UI After Deploy

If the admin panel looks outdated after a deployment (e.g. an editor toolbar on the Dashboard, or buttons that do nothing), it is almost always a caching layer serving old files. Work through these with whoever manages your hosting, top to bottom:

1. **Duplicate containers**: a rolling update can leave old and new code serving traffic side by side.
2. **Stale compiled templates**: production caches compiled templates; they must be cleared inside the container, then the container restarted.
3. **Stale CSS/JS behind a CDN or proxy**: changed files automatically get a fresh URL, so a still-outdated file means the CDN/proxy is serving its own cached copy. Purge the CDN/proxy cache for the assets path.

::: tip FOR SYSADMINS
Exact commands for each layer (orchestrator task lists, cache-clear commands, cached-URL checks) live in the deployment runbooks. Local dev is unaffected because it disables template caching and cache-busting.
:::

## Lost or Changed APP_KEY

The `APP_KEY` is the key Vale uses to encrypt stored passwords and API keys. If it is lost or changed, for example after moving to a new server, those settings become unreadable: payments, emails, social login and two-factor authentication stop working until they are entered again.

::: tip Logins
User logins with their passwords will keep working, so you should not worry about being completely locked out.
:::

### Recovery Steps

1. **Try to get the old key back first.** If you have a backup of the `.env` file, ask your host to restore the `APP_KEY` from it. Everything works again right away and you can skip the rest.

2. **Otherwise ask your host for a new key.** They follow [CLI Commands → `key:generate`](./cli/maintenance#key-generate), which shows a new key and lists every setting that must be entered again, and put the key into the `.env` file.

3. **Re-enter affected settings:**
   Go to **Settings** in the admin panel and re-enter:
   - Payment gateway credentials (Stripe, PayPal, Mollie, etc.)
   - Mail service API keys (Mailgun, SendGrid, Resend, etc.) or SMTP password
   - SSO provider client secrets (Google, GitHub, etc.)
   - Any webhook secrets

4. **2FA Recovery:**
   Users with two-factor authentication enabled will lose access. They can:
   - Use the emergency password reset if your host has set it up
   - Contact an administrator to disable 2FA for their account

5. **Addresses may be lost.** If address encryption was on (`ENCRYPT_PII=true`), the names and addresses in existing orders and customer accounts stay unreadable with a new key. Customers have to enter them again. If it was off, addresses are not affected.

6. **Verify:** ask your host to run the [health check](./cli/maintenance#doctor); it confirms that all encrypted settings are readable.

::: warning Backups
Ask your host to keep a backup of the `.env` file in a secure location. The `APP_KEY` cannot be recovered if lost.
:::

::: tip See also
See [CLI Commands](./cli) for more information about the doctor command.
:::

::: tip STILL STUCK?
If you can't find the answer here, please check our [GitHub Issues](@gitRepo@/issues) or community forums.
:::

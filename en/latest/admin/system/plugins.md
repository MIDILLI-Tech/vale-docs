# Plugins

Plugins add features that are not part of Vale itself. **System → Plugins** shows what is installed and lets you add, switch on, update and remove them.

::: warning ONLY INSTALL PLUGINS YOU TRUST
A plugin runs with full access to your site. Vale checks it and shows what it asks for, but that check cannot prove a plugin is harmless.
:::

## Who can manage plugins

Only **Admin** and **Super Admin** can manage plugins by default. To allow another role, give it the **Manage Plugins** permission under **Users → Roles**. Roles without it do not see the Plugins page at all.

## Installing a plugin

1. Open **System → Plugins** and find the **Install plugin** card at the top.
2. Choose the plugin's ZIP file and upload it.
3. Read the message: it lists what the plugin wants to access.
4. Find the plugin in the list and click **Enable** when you are ready.

A new plugin is always installed **switched off**, so nothing runs before you enable it. If a plugin with the same name is already installed, the upload is refused; use **Update** on its row instead.

## Enabling and disabling

Use the power icon on the plugin's row. Before a plugin is enabled, Vale checks it and shows a dialog with the access it asks for. Take a moment to read it:

| Access | What the plugin can do |
|---|---|
| `network` | Contact other servers on the internet |
| `filesystem_read` | Read files on your server |
| `filesystem_write` | Create, change or delete files on your server |
| `env` | Read server settings, which can include passwords |
| `process` | Run programs on your server |
| `code_execution` | Run code it creates itself |

::: warning
Be especially careful with a plugin that asks for `process`, `code_execution`, or `network` together with `filesystem_write`. Such a plugin can do practically anything on your server.
:::

Vale refuses to enable a plugin when:

- it uses access it did not declare,
- it needs a newer Vale version, or
- it needs another plugin that is missing or switched off.

The reason is shown at the top of the page. Disabling a plugin keeps its files and settings, so you can switch it back on at any time.

## Reading the list

| Column | Meaning |
|---|---|
| **Plugin** | Name and short description. Click the name to open the plugin's settings, if it has any |
| **Version** | Installed version, license and the result of the last update check |
| **Requires** | What the plugin needs to run (hidden by default) |
| **Status** | **Enabled**, **Disabled**, **Invalid** or **Must-Use** |
| **Capabilities** | The access the plugin asks for (hidden by default) |
| **Installed** / **Last Update** | Dates |
| **Actions** | Update, enable/disable, settings, show or hide in the sidebar, website and delete — each shown only when it applies |

Show hidden columns with the **Columns** button. Use the search box and the status filter to shorten a long list.

A **red note** means the plugin is damaged or incomplete: delete it and install it again. An **amber note** shows the last error, or a plugin it depends on that is missing. Send that text to the plugin's author.

### Sidebar visibility and order

Some plugins add a link to the sidebar. The eye button hides or shows that link for all administrators without disabling the plugin.

To change the order of the sidebar, click **Reorder** at its bottom, drag the entries and click **Save Order**. Entries inside a group can only be moved within that group. **Reset Order** restores the default.

## Updating plugins

Click **Check for plugin updates** to look for new versions. Vale also checks once a day when automatic update checks are on, and shows a notice on the dashboard. Plugins are never updated without you.

When an **Update** button appears on a row, click it. Vale saves a copy of the current version first and restores it if something goes wrong. If the new version asks for more access than the old one, you are asked to confirm.

If the button does not appear, the reason is shown under the version, for example because the update needs a newer Vale version. Plugins without an update source are updated by their author's instructions.

## Deleting a plugin

Click the trash icon and decide about **Include settings and data**:

- **Unchecked:** the plugin is removed, its settings and data stay. Choose this if you may install it again.
- **Checked:** settings and data are deleted as well. This cannot be undone.

If the data cannot be removed cleanly, Vale stops before deleting anything and shows the reason.

## Switching all plugins off

**Enable plugin system** at the top of the page switches all plugins off or on at once, which is handy for finding out whether a plugin causes a problem. Nothing is deleted: when you switch it back on, exactly the same plugins are active again.

While it is off, **Plugins** disappears from the sidebar. You find the page again under **Settings → General → Features**.

## Must-use plugins

Rows marked **Must-Use** were placed on the server by your host or developer and are always active. You cannot disable or delete them here; ask whoever manages your server. Only the switch for all plugins turns them off as well.

## All plugins switched off

If a banner says that the operator kill switch is active, plugins were switched off on the server, usually because one of them broke the admin panel. Forward the box below to whoever manages your hosting.

::: tip FOR SYSADMINS
- **Admin panel broken by a plugin?** Create `content/plugins/.disabled` or set `DISABLE_PLUGINS=1`. Remove it again to load the plugins; which ones are enabled is kept.
- **Follow-up:** the [incident checklist](../../developer/security/#emergency-plugin-shutdown) covers what to review once the site is stable.
- **Failed database changes:** the **Status** column shows pending or failed migrations. Fix the cause and re-run them with [`plugin:migrate`](./cli/plugins#plugin-migrate).
- **Command line:** installing, updating and enabling also work with the [plugin commands](./cli/plugins).
- **Files:** plugins live in `content/plugins/`, must-use files in `content/mu-plugins/`. Format, hooks, permissions, update feeds and migrations are covered in [Developer: Plugins](../../developer/plugins).
:::

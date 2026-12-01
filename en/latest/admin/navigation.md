# Admin Sidebar

The sidebar on the left is the main navigation of the admin panel. Every screen you can open is listed there, grouped under headings such as **Content**, **E-Commerce** and **Settings**.

You can hide it completely, drag it to any width, shrink it into an icon bar, and arrange the entries in your own order. This page is about that bar itself, not about the pages it links to.

## Show and hide the sidebar

Click the menu button in the top-left corner of the header to close the sidebar and give the whole window to the page you are working on. Click it again to bring it back.

- Your choice is remembered in the browser you are using, so the panel opens the way you left it. Nothing changes for other administrators.
- On a phone, or in a narrow window, the sidebar slides in over the content instead of sitting next to it. Close it with the ✕ button inside it, or press <kbd>Esc</kbd> while no dialog is open.

## Resize the sidebar

Move the pointer onto the right edge of the sidebar until it turns into a resize cursor, then drag:

- **Wider** gives long page and section names more room.
- **Narrower** frees space for the page you are editing. Drag far enough left and the sidebar becomes an [icon bar](#the-icon-bar).
- The width you pick is remembered in your browser, so every admin screen opens at that size.

On a phone or in a narrow window the sidebar keeps its standard width and the resize handle is hidden.

The handle stays invisible until you move the pointer onto the sidebar, so nothing is drawn while you work.
**Double-click** the handle to forget your own width and go back to the default for the current [Admin Density](./settings/general#admin-appearance).

With a denser [Admin Density](./settings/general#admin-appearance) the sidebar starts narrower, to match the tighter text and spacing. As soon as you drag the handle yourself, your own width is used at every density.

## The icon bar

Below a certain width, names disappear and only icons stay. Group headings turn into thin divider lines, so the sections remain distinguishable.

Hover an icon (or tap it on a touch screen) and its name appears in a tooltip. **Reorder** and **Save Order** are hidden at this width: widen the sidebar first if you want to change the order.

## Long names

At any width, an entry name or a section heading that does not fit is shortened with an ellipsis. Hovering the entry shows the full name in a tooltip, so nothing becomes unreadable when the sidebar is narrow.

## Scrolling

Only the list of entries scrolls. The site name above it stays in place, and the page beside the sidebar scrolls on its own, so the two never compete for the same scrollbar.

## Ordering the entries

1. Scroll to the bottom of the sidebar and click **Reorder**.
2. Drag the entries into the order you want. Inside a group, entries can only be moved within that group.
3. Click **Save Order**. **Reset Order** restores the default order.

The order is stored for the whole site and applies to every administrator, including [plugin](./system/plugins#sidebar-visibility-and-order) entries.

## What appears in the sidebar

The sidebar only lists what the current account can actually use:

- **Role permissions**: entries your [role](./users#roles-permissions) does not allow are never shown.
- **Switched-off modules**: turning a module off in **[Settings → General → Features](./settings/general#features)** removes its entries, together with its settings tab, until you switch it back on.
- **Custom content types**: every type you create adds its own [section](./content/content-types) here.
- **Plugins**: a plugin that declares a menu entry appears here while it is enabled, and its entry can be hidden without [disabling the plugin](./system/plugins#sidebar-visibility-and-order).
- **Updates**: when a new Vale version is available, the entry that leads to updates is marked with a green dot.

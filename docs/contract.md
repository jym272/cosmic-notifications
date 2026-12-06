# D-Bus Contract — how to send notifications to this daemon

Reference for any tool that wants to display notifications on this system. Everything below was
tested live against the daemon (spec 1.2, server name `cosmic-notifications`). Runnable examples:
[scripts/](scripts/).

Bus: **session** · Name: `org.freedesktop.Notifications` · Path: `/org/freedesktop/Notifications`
· Interface: `org.freedesktop.Notifications`

## Capabilities (as advertised by `GetCapabilities`)

`body`, `icon-static`, `persistence`, `actions`, `action-icons`, `body-markup`,
`body-hyperlinks`, `sound`

## Notify

```
Notify(app_name s, replaces_id u, app_icon s, summary s, body s,
       actions as, hints a{sv}, expire_timeout i) → (id u)
```

```sh
gdbus call --session --dest org.freedesktop.Notifications \
  --object-path /org/freedesktop/Notifications \
  --method org.freedesktop.Notifications.Notify \
  "my-app" 0 "dialog-information" "Title" "<b>bold</b> body" \
  "[]" "{}" 5000
```

- `replaces_id`: pass a previous id to update that notification in place; `0` for new. The reply
  is that same id. Only *displayed* notifications are replaced in place — if the id already
  expired or was closed, the call silently creates a new card with that id. A replacement does
  **not** restart the expiry timer: the card still disappears on the original notification's
  schedule, so re-sending every second to "keep it alive" does not work (use `expire_timeout: 0`).
  A replacement also **replaces the notification wholesale — `actions` included**. Actions are
  not inherited: re-send the full `actions` array on *every* `Notify` call, or the card keeps its
  appearance and silently stops invoking anything (see
  [Actions and click handling](#actions-and-click-handling)).
- `app_icon`: theme icon name, or a `file://` URL.
- Summary renders **first line only**. Body renders at 12 px below it.

## expire_timeout semantics (verified)

| Value | Behavior |
|---|---|
| `> 0` | Honored, but clamped to a per-urgency cap (below) |
| `0` | **Persistent** — stays until clicked/dismissed |
| `-1` | Server default: 3000 ms |

| Urgency (hint) | Default max display time |
|---|---|
| `0` low | 3000 ms |
| `1` normal (default) | 5000 ms |
| `2` critical | **uncapped** — your value used as-is |

To exceed 5 s, send `urgency: <byte 2>`. Caps are user-configurable (see architecture.md §Config).

## Body markup

HTML subset only (Freedesktop spec — **not** Markdown): `<b>`, `<i>`, `<u>`, `<a href="…">`,
`<br>`. Anything else is stripped/ignored (`<img>` not implemented).

**Escape your free text.** The body is parsed as HTML, so `<` and `&` in user-supplied text must
be sent escaped: `&lt;` `&gt;` `&amp;` `&quot;` `&apos;`, or numeric refs (`&#60;`, `&#x3E;`).
The daemon decodes those after tag parsing — a decoded `<` never opens a tag. Unknown entities
(`&nbsp;`) and lone ampersands (`Q&A`) are left as-is rather than dropped. Replace `&` **first**,
or you re-escape the entities you just introduced; copy the helper in
[scripts/escape-body.sh](scripts/escape-body.sh).

`<a href="…">` is **clickable**: the link opens in the desktop's default handler (`xdg-open`),
with the XDG activation token passed through so the browser gets focus. Details:

- Only `http:`, `https:` and `mailto:` URLs are accepted. Anything else — `file:`, `javascript:`,
  app-specific schemes — and relative hrefs render as plain text, unstyled and inert. Link styling
  (accent color + underline) therefore always means "this opens something".
- Innermost `<a>` wins: a nested anchor never inherits an outer href, so a rejected inner href
  stays inert rather than borrowing the outer URL.
- Tag names are matched case-sensitively (upstream behavior): `<A HREF="…">` is not a link, same
  as `<B>` is not bold.
- The card shows the link **text**, not its destination, and there is no hover preview — a body
  can label an arbitrary URL as anything. Only render bodies from senders you trust.
- Clicking a link does **not** invoke the notification's action or dismiss the card; the click is
  consumed by the link. Clicking anywhere else on the card behaves as before.
- The daemon does not emit `ActionInvoked` for link clicks — no listener is needed, so this works
  for fire-and-forget senders. For "click anywhere on the card opens X", still use a `default`
  action (below).

## Hints

| Hint | Type | Notes |
|---|---|---|
| `urgency` | `y` | 0/1/2 — affects the timeout cap, and with the user setting `show_over_fullscreen: UrgentOnly` only urgency ≥ 2 is drawn over fullscreen windows (anything other than 0/1/2 is treated as low for the cap) |
| `image-path` | `s` | **must be `file://` URL**; bare string = theme-icon name. Renders 16 px |
| `image-data` | `(iiibiiay)` | raw image struct; also 16 px |
| `sound-name` / `sound-file` | `s` | parsed but **never played** — the daemon advertises the `sound` capability with no sound implementation |
| `suppress-sound`, `transient`, `resident`, `category`, `desktop-entry`, `action-icons`, `x`, `y` | | accepted and parsed; only `transient` (skips the applet/history feed) changes behavior |

## Actions and click handling

The popup card renders **no action buttons**, and has exactly **two** click targets:

| Target | Effect |
|---|---|
| The card body (everything else) | invokes an action, then closes the card |
| The ✕ button | closes the card, invokes **nothing** |

A body click invokes: the `default` action if present → else the first action → else it just
dismisses. The ✕ never invokes anything under any timing — it is wired straight to the dismiss
path and cannot reach the action code at all. A body hyperlink is a third target of sorts: it
swallows the click entirely (see above), so it neither invokes nor dismisses.

For actions, the daemon launches nothing — body hyperlinks (above) are the one thing it opens
itself. On a card-body click it only emits:

1. `ActivationToken(id u, token s)` — XDG activation token so the app you launch gets focus.
2. `ActionInvoked(id u, action_key s)`.

in that order, followed by `NotificationClosed(id, 2)` as the card closes.

### The applet history feed is a second activation path

Clicking an entry in the panel applet's notification history emits the **same** two signals as a
card-body click, and works on a notification that has already expired off-screen. Expiry is not
disposal: an expired notification moves to a `hidden` queue (capped at 200 entries) that is
searched on activation, so its feed entry stays clickable long after the popup is gone. Only the
`transient` hint keeps a notification out of the feed entirely.

Activating from the feed consumes the entry, so a given id fires at most once. Treat the feed as
a best-effort second path rather than your primary one: it depends on `cosmic-applet-notifications`
being alive, and if that applet dies the popup path keeps working while every feed click silently
does nothing (the daemon logs `Failed to notify applet of notification I/O error: Broken pipe`).

**Your process must be alive and subscribed** to act on these. Fire-and-forget senders get
dismiss-on-click only. Minimal shell pattern (full version: `scripts/click-to-open.sh`):

```sh
gdbus monitor --session --dest org.freedesktop.Notifications   # watch for ActionInvoked (uint32 <id>, 'default')
```

Real apps should use libnotify / zbus / Gio, which handle the subscription for you.

## Other methods and signals

- `CloseNotification(id)` — programmatic close.
- `NotificationClosed(id, reason)` — spec reasons are 1 expired, 2 dismissed, 3 CloseNotification,
  4 undefined, but **this daemon only ever sends 2 and 3** (verified live):

  | What happened | Signals emitted |
  |---|---|
  | Notification expired on its own | **none at all** |
  | User dismissed the card (✕) | `(id, 2)` |
  | User clicked the card body or a feed entry | `ActivationToken`, `ActionInvoked`, then `(id, 2)` |
  | Client called `CloseNotification(id)` | `(id, 3)` **and** `(id, 2)` — two signals |

  Reason 2 therefore does **not** mean "dismissed" — it trails a successful activation just as it
  trails a ✕. The presence of a preceding `ActionInvoked` is the only way to tell the two apart,
  so never branch on the close reason to decide whether the user acted on a notification.

  So do not treat `NotificationClosed` as a reliable end-of-life event, do not expect reason 1,
  and make your handler idempotent — a programmatic close delivers it twice.
- `GetServerInformation()` → `("cosmic-notifications", "System76", "0.1.0", "1.2")`.

## Scripts

| Script | Demonstrates |
|---|---|
| [scripts/hello.sh](scripts/hello.sh) | Minimal Notify call |
| [scripts/markup-test.sh](scripts/markup-test.sh) | b/i/u/a markup, clickable links, entity escaping |
| [scripts/escape-body.sh](scripts/escape-body.sh) | reusable `escape_body()`; same text unescaped vs escaped |
| [scripts/persistent.sh](scripts/persistent.sh) | `expire_timeout=0` + critical urgency |
| [scripts/click-to-open.sh](scripts/click-to-open.sh) | default action + ActionInvoked listener → launches an app |

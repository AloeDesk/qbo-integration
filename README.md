# AloeDesk QuickBooks Integration: public pages

Static pages that Intuit's developer portal asks for before it issues
production keys. The integration itself is a private Hermes task that checks
and adds time entries in AloeDesk's own QuickBooks Online company. It is not a
published app.

Served by GitHub Pages from `main`, folder `/` (root), at
`https://aloedesk.github.io/qbo-integration/`.

**This repository is public.** It holds only these pages. Never commit the
Hermes task, the Intuit client ID or secret, tokens or a `.env` file here.

## What goes in each Intuit field

Intuit Developer portal, your app, **Keys and credentials > Production > App
Details**, and **Settings > Redirect URIs > Production**:

| Intuit field | URL |
|---|---|
| End-user license agreement URL | `https://aloedesk.github.io/qbo-integration/terms.html` |
| Privacy policy URL | `https://aloedesk.github.io/qbo-integration/privacy.html` |
| Host domain | `aloedesk.github.io` |
| Launch URL | `https://aloedesk.github.io/qbo-integration/` |
| Disconnect URL | `https://aloedesk.github.io/qbo-integration/disconnect.html` |
| Connect/Reconnect URL | `https://aloedesk.github.io/qbo-integration/` |
| Production redirect URI | `https://aloedesk.github.io/qbo-integration/callback.html` |

## How the redirect works without a backend

Intuit only redirects production sign-ins to an `https` address that is not an
IP address, so `localhost` is out. `callback.html` is that address. It only
displays the `code` and `realmId` Intuit appends to the URL, and sends nothing
anywhere. The Hermes task then exchanges the code for tokens itself, using the
client secret it keeps locally, and passes this same callback URL as
`redirect_uri` in the exchange. The code alone is useless without the secret.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Landing page, used as the Launch and Connect/Reconnect URL |
| `terms.html` | End-user license agreement |
| `privacy.html` | Privacy policy |
| `disconnect.html` | Where Intuit sends you after disconnecting the app |
| `callback.html` | OAuth redirect target, shows the authorization code |
| `style.css` | Shared styles |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

To change a page, edit it, commit and push to `main`. GitHub Pages republishes
within a minute or two.

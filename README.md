# OAuth redirect site

Plaid needs a **universal link** to hand control back to Headroom after a user
signs in at their bank's own site. Custom URL schemes are explicitly not
supported — it has to be a real `https://` URL that Apple can verify belongs to
your app.

These files are that site. Everything is filled in for your app already:

- **App ID:** `ANBF345RK2.Aryan.Headroom` (Team ID + bundle ID)
- **Redirect path:** `/plaid-oauth`

---

## 1. Publish it

**The association file must sit at the root of the domain.** Apple only looks at
`https://<domain>/.well-known/apple-app-site-association` — it will not find it
under a subpath. That means a GitHub **user site**, not a project site.

1. Create a repo named exactly `<your-github-username>.github.io`.
2. Copy everything in this folder into the root of that repo:

   ```
   .nojekyll
   .well-known/apple-app-site-association
   index.html
   plaid-oauth.html
   _headers
   ```

3. Push. Settings → Pages → confirm it's building from `main` / root.

Your redirect URI is then:

```
https://<your-github-username>.github.io/plaid-oauth
```

> **`.nojekyll` is not optional.** GitHub Pages runs Jekyll by default, and
> Jekyll silently ignores any folder starting with a dot — including
> `.well-known`. Without that file your association file 404s and universal
> links never work, with no error to tell you why.

## 2. Verify it before touching Xcode

```bash
curl -i https://<your-username>.github.io/.well-known/apple-app-site-association
```

You need:

- **200**, not 404 — a 404 means `.nojekyll` is missing or Pages hasn't built yet
- **No redirects** — Apple rejects the file if fetching it redirects
- Valid JSON body matching this folder's file

Then check Apple's own view of it (it fetches through a CDN, and caches):

```
https://app-site-association.cdn-apple.com/a/v1/<your-username>.github.io
```

If that returns your JSON, Apple can see it. It can take up to 24 hours to
appear the first time.

### If Content-Type is the problem

GitHub Pages serves extensionless files as `application/octet-stream`. Apple's
CDN usually tolerates this now, but if universal links refuse to work and
everything else checks out, that's the likely culprit — and GitHub Pages can't
set custom MIME types.

The fix takes five minutes and keeps the same repo: connect it to **Cloudflare
Pages** or **Netlify** instead (both free, both deploy from GitHub). The
`_headers` file in this folder is already written for them and forces
`Content-Type: application/json`. Your redirect URI becomes that host instead.

## 3. Xcode

Target → **Signing & Capabilities** → **+ Capability** → **Associated Domains**.

Add exactly:

```
applinks:<your-github-username>.github.io
```

No `https://`, no path, no trailing slash.

## 4. Plaid dashboard

**Developers → API → Allowed redirect URIs → Add.** Paste the full URL:

```
https://<your-github-username>.github.io/plaid-oauth
```

It has to match what the server sends, character for character.

## 5. Tell the server about it

```bash
supabase secrets set PLAID_REDIRECT_URI="https://<your-username>.github.io/plaid-oauth"
```

`bank-link-token` only sends `redirect_uri` when this is set, so nothing breaks
before you get here — and unsetting it puts you back to the non-OAuth flow.

## 6. Test

Delete and reinstall the app (associated domains are only re-fetched on
install), then connect a bank that uses OAuth. In sandbox that's **First
Platypus Bank** — the one that showed you the "redirect_uri is missing"
warning. That warning should now be gone.

---

## Why each piece exists

| Piece | Without it |
|---|---|
| `.well-known/apple-app-site-association` | iOS has no proof the link belongs to your app; the URL opens in Safari and the flow dead-ends |
| `.nojekyll` | Jekyll drops the `.well-known` folder and the file 404s |
| Associated Domains entitlement | iOS never even looks for the association file |
| Dashboard registration | Plaid rejects `/link/token/create` with an invalid-redirect error |
| `PLAID_REDIRECT_URI` secret | Link runs without a redirect URI and OAuth banks can't return |
| `index.html` / `plaid-oauth.html` | Someone opening the link without the app installed gets a 404 instead of an explanation |

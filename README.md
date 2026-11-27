# yantara-site

The public one-page site for **yantara.co.uk**, hosted on GitHub Pages.

On the boat Wi-Fi, the same name opens the on-board guest guide instead (see [yantara-boat](https://github.com/neilhammet/yantara-boat)), because the boat's own DNS answers for `yantara.co.uk`.

## Files

| File | What |
|---|---|
| `index.html` | The page (styles and script inline) |
| `yantara.jpg` | **Add this:** a landscape photo of her, ideally about 2400 px wide and under 500 KB. The page shows a sea-and-sky gradient until it exists. |
| `CNAME` | Tells GitHub Pages the custom domain |

To change the photo or text, edit, commit and push. Pages updates within a minute or two.

## One-time setup

### GitHub Pages
Repo → **Settings → Pages**: source **Deploy from a branch**, `main` / root. Custom domain `yantara.co.uk`. Once the DNS check passes, tick **Enforce HTTPS**.

Also in your account: **Settings → Pages → Add a domain** → verify `yantara.co.uk` with the TXT record GitHub gives you. This stops anyone else claiming the domain on GitHub.

### DNS at Gandi (`yantara.co.uk` → DNS records)

| Name | Type | Value |
|---|---|---|
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `www` | CNAME | `neilhammet.github.io.` |

Leave Gandi's **MX** and **SPF** records as they are: email forwarding needs them. The on-board site's certificate check adds and removes its own `_acme-challenge` TXT record, which doesn't touch any of these.

### Email: captain@yantara.co.uk
Gandi → `yantara.co.uk` → **Email → Forwarding addresses** → `captain` → your Gmail address. Then send a test from a different account.

The page's button opens a `mailto:` link. The address is only assembled by a script on the page, so simple spam scrapers miss it.

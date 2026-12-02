# kardias.com

A small static personal site, hosted free on **GitHub Pages** with automatic HTTPS (Let's Encrypt).

| URL | File |
| --- | --- |
| https://kardias.com/ (and `www`) | `index.html` |
| https://kardias.com/family-planner/ | `family-planner/index.html` |
| https://kardias.com/family-planner/privacy.html | `family-planner/privacy.html` |

`CNAME` tells GitHub Pages the custom domain. `.nojekyll` makes it serve the files as they are.
The two `family-planner` pages are copies of `family-planner/site/family-planner/` in the Family Planner repo; keep them in step by copying, not editing here.

## Why GitHub Pages

- Free, custom domain, automatic HTTPS, and you already have a GitHub account.
- DNS stays at GoDaddy. Only the web records change, so the email records are never touched.
  (Cloudflare Pages would need the domain's nameservers moved to Cloudflare to serve the bare `kardias.com`, which means re-creating every record, email included.)
- The GoDaddy Website Builder can't serve your own HTML files, so it can't host the privacy policy as written.

No purchase is needed.

## What the domain had before (checked 2 December 2026)

| Name | Type | Value | What it is | Action |
| --- | --- | --- | --- | --- |
| `@` | A | `50.63.8.211` | Old GoDaddy shared Windows/Plesk hosting server (`*.secureserver.net`, IIS 10). It shows Plesk's "no web site at this address" page: no site is set up for this domain there. | **Replace** |
| `www` | CNAME | `@` | Follows `@` to the old server | **Change** |
| `ftp` | CNAME | `@` | Leftover from the old hosting | **Delete** |
| `@` | MX | `mx1.improvmx.com` (10), `mx2.improvmx.com` (20) | Email forwarding through ImprovMX | **Keep** |
| `@` | TXT | `v=spf1 include:spf.improvmx.com ~all` | Lets ImprovMX send for the domain | **Keep** |
| `@` | TXT | `NETORGFT….onmicrosoft.com` | Old Microsoft 365 (via GoDaddy) ownership record | **Keep** (harmless) |
| `pay` | CNAME | `paylinks.commerce.godaddy.com` | GoDaddy Payments pay links (has its own certificate) | **Keep** |
| `@` | NS | `ns45/ns46.domaincontrol.com` | GoDaddy DNS | **Keep** |

No CAA records, so nothing blocks the certificate.

## Setup steps (you do these)

### 1. Put the repo on GitHub

In PowerShell, from this folder:

```powershell
gh auth login
```

```powershell
gh repo create kardias-site --public --source . --remote origin --push
```

(GitHub Pages is free only for public repos. Everything in this repo is meant to be public anyway.)

### 2. Turn on GitHub Pages

1. Open https://github.com/laughsloudly/kardias-site/settings/pages
2. **Build and deployment** → Source: **Deploy from a branch**. Branch: **main**, folder **/ (root)**. **Save**.
3. **Custom domain** should already say `kardias.com` (from the `CNAME` file). If it is empty, type `kardias.com` and **Save**.
   Leave **Enforce HTTPS** for step 5; it can't be ticked yet.

### 3. Verify the domain with GitHub (recommended)

This stops anyone else's GitHub repo from claiming `kardias.com`.

1. Open https://github.com/settings/pages (your profile settings, not the repo's) → **Add a domain** → `kardias.com` → **Add domain**.
2. GitHub shows a TXT record: a name like `_github-pages-challenge-laughsloudly` and a random value. Keep that page open; you add the record in step 4.
3. After step 4, come back and click **Verify**.

### 4. Change DNS in GoDaddy

Go to https://dcc.godaddy.com/control/portfolio → **kardias.com** → **DNS** → **DNS Records**.

First, on the **Forwarding** tab, make sure no domain forwarding is set. Forwarding overrides the A record.

Then:

1. **Delete** the `A` record `@` → `50.63.8.211`.
2. **Add** four `A` records, Name `@`, TTL 1 Hour:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. Optional, for IPv6: **Add** four `AAAA` records, Name `@`:
   `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
4. **Edit** the `CNAME` record `www`: Value `laughsloudly.github.io`.
5. **Delete** the `CNAME` record `ftp`.
6. **Add** the `TXT` record from step 3: Name `_github-pages-challenge-laughsloudly` (GoDaddy adds `.kardias.com` itself), Value as shown by GitHub.
7. **Do not touch** the `MX` records, the two `TXT` records on `@`, the `pay` record, or the `NS`/`SOA` records. Your email and GoDaddy pay links depend on them.

Do **not** publish the GoDaddy Website Builder "Coming Soon" draft: publishing it points the domain back at GoDaddy. You can delete the draft whenever you like.

### 5. Wait, then turn on HTTPS

- DNS changes usually show within minutes, sometimes up to an hour.
- On https://github.com/laughsloudly/kardias-site/settings/pages, wait for **DNS check successful**. GitHub then requests the certificate; this usually takes minutes, occasionally up to a day.
- When the **Enforce HTTPS** box can be ticked, tick it. `http://` then redirects to `https://`, and `www` redirects to `kardias.com`.
- If it sticks on "certificate not yet created" for over an hour after the DNS check passed: clear the Custom domain field, **Save**, type `kardias.com` again, **Save**.
- GitHub adds `www.kardias.com` to the certificate only if `www` already pointed at `laughsloudly.github.io` when the certificate was requested. If `https://www.kardias.com` gives a certificate error while `https://kardias.com` works, do the same remove-and-re-add of the Custom domain to get a new certificate that covers both, then tick **Enforce HTTPS** again.

### 6. Check

```powershell
foreach ($u in 'https://kardias.com/','https://www.kardias.com/','https://kardias.com/family-planner/','https://kardias.com/family-planner/privacy.html') { curl.exe -sSL -o NUL -w "%{http_code}  %{url_effective}`n" $u }
```

Every line should start with `200`. Also send a test email to an address at `kardias.com` to confirm forwarding still works.

### 7. Google OAuth Branding

In Google Auth Platform → **Branding**:

- Application home page: `https://kardias.com/family-planner/`
- Application privacy policy link: `https://kardias.com/family-planner/privacy.html`
- Authorized domains: `kardias.com`

If Google asks you to prove you own the domain, use Google Search Console (https://search.google.com/search-console) → **Add property** → **Domain** → `kardias.com`. It gives a `google-site-verification=…` TXT value: in GoDaddy, **add** it as a new `TXT` record on `@`, alongside the existing ones (don't replace them).

## Updating the site

Edit or add files, commit, and `git push`. GitHub Pages republishes within a minute or two.

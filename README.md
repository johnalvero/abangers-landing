# abangers.com — domain-for-sale landing page

A single-page, zero-dependency static site (humor included) for selling the domain.
Files: `index.html` (the page), `404.html` (bonus), this README.

## The one thing to edit
In `index.html`, near the bottom in `<script>`:

```js
const CONTACT_EMAIL = "your-email@example.com";   // ← where offers should land
```

Tip: don't expose your personal Gmail to scrapers. Use **Cloudflare Email Routing**
(free) to make `sales@abangers.com → your inbox`, then put `sales@abangers.com` here.

## Deploy to Cloudflare Pages

**Option A — drag & drop (fastest, no git):**
1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Drag this whole folder in → **Deploy**. You get a `*.pages.dev` URL instantly.

**Option B — connect a git repo (auto-deploys on push):**
1. Push this folder to GitHub.
2. Pages → **Connect to Git** → pick the repo.
3. Build settings: **Framework preset = None**, **Build command = (blank)**,
   **Output directory = `/`** (the files are already static).

## Point abangers.com at it

The domain's DNS is at GoDaddy now. Two ways:

**Recommended — move the domain to Cloudflare** (keeps everything in one place + free
SSL, CDN, Email Routing):
1. In Cloudflare: **Add a site** → `abangers.com` → it scans existing DNS.
2. Cloudflare gives you **two nameservers**.
3. In **GoDaddy** → your domain → **Nameservers** → **Change** → enter Cloudflare's two
   nameservers. (Propagates in minutes–hours.)
4. In Cloudflare Pages → your project → **Custom domains** → add `abangers.com`
   (and `www`). Cloudflare wires DNS + SSL automatically.

**Or keep DNS at GoDaddy** and just point it:
- After adding the custom domain in Pages, Cloudflare shows a target (a CNAME to your
  `*.pages.dev`). In GoDaddy DNS, add that CNAME for `www`, and for the root
  `abangers.com` use GoDaddy **Forwarding** (or an ALIAS/ANAME if available) to the
  Pages URL. (Moving nameservers to Cloudflare is cleaner — root domains + CNAMEs are
  fiddly at GoDaddy.)

## Optional: also list it on a marketplace
A landing page + a marketplace listing convert better together. Consider listing on
**Dan.com / Afternic / Sedo** with a "Buy now" or "Make offer", and link it from the
page's CTA.

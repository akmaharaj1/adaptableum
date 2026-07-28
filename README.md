# Ak Security — site

Plain HTML/CSS, no build step, no dependencies. Free to host, easy to keep secure.

## Files
- `index.html`, `services.html`, `about.html`, `contact.html`
- `style.css` — shared styling
- `_headers` — security headers (Cloudflare Pages reads this automatically)
- `.well-known/security.txt` — vulnerability disclosure contact

## Before you deploy — fill these in
1. `contact.html` — replace `YOUR_FORM_ID` with your real Formspree form ID (sign up free at formspree.io)
2. `.well-known/security.txt` — replace `security@yourdomain.com` and `yourdomain.com` with your real address/domain
3. `index.html` / `about.html` / `services.html` — swap any placeholder wording for your own once you're happy with the structure

## Deploy — Cloudflare Pages (recommended: free, headers work out of the box)
1. Push this folder to a new GitHub repo
2. Go to Cloudflare dashboard → Workers & Pages → Create → Pages → connect your GitHub repo
3. Build settings: none needed — framework preset "None", build command blank, output directory `/`
4. Deploy. You'll get a `*.pages.dev` URL immediately
5. In the same project, go to Custom Domains → add your registered domain
6. If your domain's DNS isn't on Cloudflare yet, add the domain to Cloudflare (free plan) first, then update your registrar's nameservers to the two Cloudflare gives you

## After deploy — lock down the domain (from the checklist)
- Cloudflare dashboard → your domain → DNS → enable DNSSEC
- SSL/TLS → set mode to "Full (strict)"
- SSL/TLS → Edge Certificates → turn on "Always Use HTTPS" and HSTS
- Security → WAF → enable, turn on Bot Fight Mode (free tier)
- Registrar → enable transfer/registrar lock, turn on 2FA on registrar + Cloudflare + GitHub accounts

## Alternative: GitHub Pages
Works for hosting, but won't apply the `_headers` file (no custom header support). Put Cloudflare in front of it as a proxy (orange-cloud DNS record) to get the headers and WAF anyway — same DNS steps as above, just point the CNAME at `<yourusername>.github.io` instead of Cloudflare Pages.

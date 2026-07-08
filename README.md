# axolingua-site

Public marketing website for [Axolingua](https://axolingua.com) — a boutique bilingual tutoring studio in Mexico City. Jekyll static site, bilingual (Spanish default at root, English under `/en/`), deployed on Netlify.

The site has one job: get visitors to request the **free 45-minute consultation + sample class**.

## Stack

Jekyll 4.3 · jekyll-polyglot (i18n) · SCSS · Netlify (hosting, forms, SSL). No CMS, no CRM, no Odoo, no third-party form services.

## Local setup

Requires Ruby ≥ 3.1 and Bundler.

```bash
git clone git@github.com:axolingua/axolingua-site.git
cd axolingua-site
bundle install
bundle exec jekyll serve
# → http://localhost:4000 (Spanish) · http://localhost:4000/en/ (English)
```

Note: Netlify Forms only work on Netlify — local form submits will 404. Test the form flow on a deploy preview.

## Editing content (Laura: start here)

All copy lives in plain YAML files under `_data/` — never edit HTML files to change text.

| File | What it holds |
|---|---|
| `_data/strings.yml` | Nav, buttons, footer, form labels, WhatsApp messages |
| `_data/pages/home.yml` | Home page copy (ES + EN) |
| `_data/pages/programs.yml` | Programs page framing copy |
| `_data/pages/about.yml` | About page story + philosophy |
| `_data/pages/contact.yml` | Contact page copy |
| `_data/pages/thanks.yml` | Thank-you page copy |
| `_data/programs.yml` | The four program cards |
| `_data/instructors.yml` | Instructor profiles — **verified credentials only, see note in file** |
| `_data/steps.yml` | The "how it works" steps |

Each file has an `es:` block and an `en:` block. Spanish is Mexican Spanish, **tú** register.

## Deploying on Netlify

1. **Create the site:** Netlify → "Add new site" → import `axolingua/axolingua-site` from GitHub. Deploys from `main`.
2. **Build settings:** picked up automatically from `netlify.toml` (`bundle exec jekyll build`, publish `_site`, Ruby 3.3.4).
3. **Forms:** after the first deploy, verify the form named `free-class` appears under Site → Forms.
4. **Form notifications (manual, required):** Site configuration → Notifications → Form submission notifications → add **two** "Email notification" entries: `lauviale@gmail.com` and `damian@d-romero.com`.
5. **Domain:** Domain management → add `axolingua.com` (+ `www` redirect to apex). At the DNS provider, point the apex to Netlify (ALIAS/A per Netlify's instructions) and `www` CNAME to the Netlify subdomain. SSL provisions automatically after DNS propagates.
6. **Subdomain safety:** `chat.axolingua.com` and `reference.axolingua.com` are separate apps — do not claim them on this Netlify site.

## Configuration values (`_config.yml`)

- `whatsapp_number` — international format, no `+` (used in `wa.me` links)
- `contact_email` — public contact address
- `plausible_domain` — set to `axolingua.com` to enable Plausible analytics; empty = no analytics script
- `portal_url` — **unset by default.** When the student portal launches, set it (e.g. `https://chat.axolingua.com`) and a "Portal" nav link appears automatically in both languages.

## Structure notes

- `_sass/_tokens.scss` — brand design tokens, deliberately self-contained so the portal and reference site can extract it verbatim.
- `_includes/` — nav, footer, CTA banner, program card, instructor card, contact form, WhatsApp button. Reusable; no copy hardcoded.
- English pages share the same slugs under `/en/` (e.g. `/en/contacto/`); hreflang alternates cover SEO equivalence.
- Launch process: see `LAUNCH_CHECKLIST.md`. Requirements: see `requirements.md`.

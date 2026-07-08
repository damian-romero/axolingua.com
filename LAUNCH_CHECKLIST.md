# Launch checklist — axolingua.com

Mapped to the "Definition of done" in the project context doc. Status as of 2026-07-07.

**Legend:** ✅ done & verified in repo · 🔶 done in repo, needs confirmation on a real Netlify deploy · 🔲 manual step, cannot be done from the repo

## Definition of done

- ✅ **ES + EN configured before any content; all strings in data files.** jekyll-polyglot configured in `_config.yml`; every string lives in `_data/` (verified by automated scan — zero hardcoded copy in layouts/includes).
- 🔶 **Home, Contact, About, Programs live in both languages.** All four pages (plus thank-you and 404) exist and render in both languages in a simulated build (Ruby/Jekyll was unavailable in the build sandbox; a Python Liquid harness rendered all 13 page-language outputs without errors). **Confirm the first Netlify deploy preview builds and both `/` and `/en/` render.**
- ✅ **Brand tokens, fonts, wordmark, components match the style guide.** Tokens verbatim in `_sass/_tokens.scss` (SCSS compiles cleanly); Fraunces/Outfit/DM Mono loaded with the exact style-guide import string; wordmark = italic pink "axo" + charcoal "lingua" (confirmed with Damián 2026-07-07); buttons, tags, CEFR badges, jade focus rings, ES|EN pill toggle, card stripes implemented.
- 🔲 **Netlify Form tested end-to-end.** Form markup is Netlify-ready (name `free-class`, honeypot, hidden `form-name` + `idioma`, per-language redirect to `/gracias/`). Manual steps: (1) after first deploy, check the form appears under Site → Forms; (2) add email notifications for **lauviale@gmail.com** and **damian@d-romero.com** (Site configuration → Notifications); (3) submit a real test in ES and EN and confirm both emails arrive and the correct thank-you page loads.
- ✅ **WhatsApp floating button with language-aware prefill on every page.** Every page via layout; prefill ES/EN from `_data/strings.yml`; number +52 1 55 7479 2013 in `_config.yml`.
- ✅ **Meta titles/descriptions, hreflang, sitemap, robots.txt, JSON-LD LocalBusiness.** Unique bilingual meta per page; hreflang alternates (es-MX / en / x-default) on every page and in the hand-built sitemap; robots.txt excludes thank-you pages; LocalBusiness JSON-LD (Mexico City) on every page.
- 🔶 **Mobile responsive verified.** Responsive CSS for nav (menu toggle ≤820px), form, two-path block, steps, banner. **Verify by hand on a phone + tablet on the deploy preview** (nav toggle, form inputs, program cards).
- 🔲 **Lighthouse ≥ 90 (performance & accessibility) on Home and Contact.** Run Lighthouse against the deploy preview. The site is static with system-light assets, one CSS file, and no JS beyond a 10-line menu toggle, so both scores should clear 90 — but confirm and address anything flagged.
- ✅ **No unverified credentials, no placeholder testimonials.** No TESOL claim for Laura; Damián presented as native Spanish / English C2 (confirmed 2026-07-07); no testimonials section exists; no pricing anywhere; automated scan confirms no rate-card values leaked.
- 🔲 **axolingua.com pointed to Netlify, SSL active.** DNS steps in `README.md` § Deploying. After propagation, confirm HTTPS on apex and `www` redirect.

## Additional manual steps (not in the original definition, but required)

- 🔲 Create the private GitHub repo `axolingua/axolingua-site` and push this folder to `main`.
- 🔲 Link the repo to a new Netlify site (settings auto-read from `netlify.toml`).
- 🔲 Decide on analytics: set `plausible_domain: "axolingua.com"` in `_config.yml` (requires a Plausible account) or enable Netlify Analytics — or leave off for launch.
- 🔲 Link the live site from the Google Business Profile once live.
- 🔲 When the student portal ships, set `portal_url` in `_config.yml` — the nav link appears automatically in both languages.

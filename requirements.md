# Requirements — axolingua.com marketing site

Derived from the project context document (`axolingua-site-context.md`). That document is authoritative; if an implementation choice conflicts with it, flag the conflict — do not work around it silently.

## Purpose

Lead generation is the site's **only** job. Every page moves visitors toward one conversion event: booking the free 45-minute consultation + sample class. No self-serve booking, no e-commerce, no student features, no pricing page (inquiry-first model).

## Stack (decided — do not relitigate)

- Jekyll static site, private GitHub repo `axolingua/axolingua-site`, Netlify deploys from `main`.
- Custom domain axolingua.com; SSL via Netlify.
- Netlify Forms for lead capture with email notification. No third-party form service, no CRM, **no Odoo anywhere**.
- WhatsApp is the primary contact channel — surfaced on every page.

## Scope (MVP)

Four pages, built in order, each shippable alone: Home → Contact → About → Programs. Plus: thank-you page, 404. Out of scope: blog, testimonials, pricing, per-program pages, conversation-group schedule, portals, heavy animation.

## Bilingual requirements

- Spanish default at root; English under `/en/`. jekyll-polyglot.
- i18n configured **before** any content. All copy — nav, buttons, form labels, meta, WhatsApp prefill — lives in `_data/` translation files. Zero hardcoded copy in layouts/includes.
- Mexican Spanish, tú register. Correct hreflang alternates; language toggle switches to the equivalent page, not the homepage.

## Lead generation requirements

- Primary CTA everywhere: ES "Solicitar mi clase gratuita →" / EN "Request my free class →".
- Contact form (Netlify Forms): name, email, WhatsApp number, program dropdown (4 programs), optional level, optional message, hidden active-language field; honeypot; redirect to bilingual thank-you page ("we reply within 24 hours, usually by WhatsApp") that repeats the WhatsApp link.
- Notifications reach both Laura and Damián (Netlify dashboard config).
- WhatsApp floating button on every page + footer/contact links; prefilled message in active language.
- SEO: unique bilingual meta title/description per page; JSON-LD LocalBusiness (Mexico City); sitemap.xml, robots.txt, canonicals, hreflang; targets like "Spanish tutor Mexico City" / "clases de inglés CDMX".
- Analytics: single lightweight script slot wired via config (Plausible-compatible); no tag manager.

## Brand requirements

- Tokens from the style guide in one extractable SCSS partial (`_sass/_tokens.scss`).
- Fonts: Fraunces / Outfit / DM Mono via Google Fonts.
- Wordmark: Fraunces light, italic pink **"axo"** + regular charcoal "lingua" (per style guide; confirmed 2026-07-07).
- Components per style guide: button variants, program tags, CEFR badges, jade focus rings, ES|EN nav pill toggle, program-card stripes, free-consultation banner.
- Ivory ground everywhere — never cold, never pure grey/white/black.
- Voice: warm not gushing; specific not vague; always "we"; free first class prominent.

## Content integrity (hard constraints)

- No unverifiable credentials. **Do not publish "TESOL certified" for Laura** (unconfirmed against her CV).
- Damián is presented as **native Spanish (Mexico), English C2** per the business plan instructor profile (confirmed 2026-07-07). Do not claim a "native English" instructor.
- Damián's pronunciation-feedback research is an emerging pilot — omitted from the site entirely.
- AI integration is stated confidently **as methodology**, not hype.
- No fabricated testimonials, student counts, outcomes, or pricing.

## Expandability

- Tokens extractable; layouts modular (nav/footer/banner/cards/form as includes).
- Nav accommodates a future "Portal" link via `portal_url` config — label already translated.
- Never reserve `/portal`, `/chat`, `/docs` — portals live on subdomains (chat.axolingua.com, reference.axolingua.com) as separate apps.
- Content as data: programs, instructors, steps in `_data/`, pages generated per language.

## Quality bar (definition of done)

See `LAUNCH_CHECKLIST.md` — includes end-to-end form test, mobile verification, and Lighthouse ≥ 90 (performance & accessibility) on Home and Contact.

# CLAUDE.md — axolingua-site

Persistent context for AI agents working in this repo. Read `requirements.md` for the full requirement set. If a requested change conflicts with anything below, **stop and flag it** — do not resolve silently.

## What this is

The public marketing site for Axolingua (axolingua.com), a boutique bilingual tutoring studio in Mexico City run by Laura Viale and Damián Romero, two academic linguists. Jekyll + jekyll-polyglot + Netlify. Spanish default at root URLs; English under `/en/`.

**The site's only job is lead generation:** every page drives toward the free 45-minute consultation + sample class, requested via the Netlify form on `/contacto/` or WhatsApp.

## Non-negotiable rules

1. **No hardcoded copy.** Every string — nav labels, buttons, form labels, meta, WhatsApp prefill — lives in `_data/` (`strings.yml`, `pages/*.yml`, `programs.yml`, `instructors.yml`, `steps.yml`). Layouts and includes only reference data.
2. **Content integrity.** Never invent or inflate credentials. Do NOT add "TESOL certified" for Laura (unconfirmed). Damián is native Spanish (Mexico) with English C2 — never "native English". No testimonials (none exist yet), no student counts, no pricing (inquiry-first; rates discussed in the free consultation). AI is described as methodology, not hype.
3. **No Odoo, no CRM, no third-party form services.** Netlify Forms only.
4. **Spanish is Mexican Spanish, tú register.** Draft Spanish first, then English. Never split a heading between languages; never switch languages mid-CTA.
5. **Brand:** tokens live only in `_sass/_tokens.scss` (extractable — the portal and reference site reuse it). Ivory backgrounds, never pure white/grey/black. Wordmark = italic pink "axo" + regular "lingua" (Fraunces light). Program colors are fixed: Expats=pink, English=jade, SSP=ochre, Groups=neutral.
6. **URL discipline:** never create `/portal`, `/chat`, `/docs`, or `/ejercicios` paths. chat.axolingua.com, reference.axolingua.com, and exercises.axolingua.com are separate apps — this site only ever links to them (`portal_url`, `exercises_url` in `_config.yml`).
7. **Out of scope for MVP:** blog, testimonials, pricing page, per-program pages, group schedules, student/teacher features, heavy animation.

## Architecture notes

- Single page file per page (`index.html`, `contacto.html`, `nosotros.html`, `programas.html`, `gracias.html`); polyglot builds each twice (ES at root, EN under `/en/`), same slugs both languages.
- Pages render **before** layouts in Jekyll, so each page re-assigns `t` (strings for active language) and `lang_prefix` at the top. Keep that pattern.
- Internal links: always `{{ lang_prefix }}/ruta/`. Language toggle uses polyglot's `{% static_href %}` to avoid auto-relativization.
- The Netlify form is named `free-class` in both languages (one inbox); hidden `idioma` field records the submitter's language.
- `assets`, `robots.txt`, `sitemap.xml`, `404.html` are in `exclude_from_localization`.
- Sitemap is hand-built (`sitemap.xml`) and lists both language URLs with hreflang; pages opt out with `sitemap: false`.

## Key facts (verified against the business plan)

- Laura Viale: M.A. Hispanic Linguistics (U. of Arizona); B.A. Translation & Interpretation (UMSA); 15+ yrs teaching; native Spanish, Italian C1, French basic. Primary instructor.
- Damián Romero: M.S. Human Language Technology; M.A. Hispanic Linguistics (U. of Arizona); PhD candidate (ABD); native Spanish (Mexico), English C2, Portuguese B1. Secondary instructor, technical lead.
- Programs: Spanish for Expats, English for Mexicans, Spanish for Specific Purposes (SSP), Conversation Groups (3–5 people).
- Taglines: EN "Language for the life you're living." / ES "El idioma para tu vida real."
- Contact: hola@axolingua.com · WhatsApp +52 1 55 7479 2013 (see `_config.yml`).

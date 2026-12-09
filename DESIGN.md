# DESIGN.md - kyriakon-site

Design system for the static site. The source of truth is the pages and
`assets/style.css`; this document records the decisions.

## Direction

The site is laid out as a broadsheet: traditional typesetting, a service directory, and
minimal technical ornament. The same layout serves the homepage, the information index, and
every supporting document. There are no cards, buttons, shadows, gradients, JavaScript, or
externally fetched assets.

## Tokens

| Token | Value | Role |
|---|---|---|
| `--paper` | `#faf7f2` | Page background |
| `--ink` | `#1c1a17` | Text, links, rules |
| `--quote-ink` | `#57514a` | Muted warm ink for constitutional quotations |
| `--crimson` | `#7b1e26` | Chi-Rho, section numbers, rubrics, link hover and focus |
| `--rule-soft` | `#bdb3a8` | Subtle divider |
| `--serif` | Iowan Old Style, Palatino, Georgia, Times New Roman, serif | All type |

## Typography and layout

- Masthead: serif, weight 600, tracking -0.025em, 36 to 58px. The face depends on the visitor's
  installed fonts. Do not replace the periods with custom glyphs and do not load a web font.
- Chi-Rho: text glyph `☧`, bold crimson, horizontal scale 1.25. It is decorative and hidden from
  screen readers.
- Body: 20px serif, line height 1.48 on the homepage and 1.6 on information pages. It is 18px on
  small screens. The masthead and navigation use 1.6 on every page, so the header does not shift
  between pages.
- Section heading: 29px bold black, ending in a full stop, 25px on small screens. The two-digit
  number is 13px monospace, crimson, without a slash or trailing punctuation. Numbers follow
  document order and are decorative.
- Links: inherited serif, weight 600, black with an underline. Crimson on hover, visible focus.
  Consecutive links are separated by whitespace and wrap naturally.
- Constitutional objects: regular-weight italic serif text (weight 400), muted warm ink
  (`--quote-ink`) and the existing thin crimson quotation rule. Keep explanatory paragraphs
  upright and regular weight in the main ink colour.
- Monospace: section numbers, the platform colophon, and literal code only.
- Main measure: 880px including padding, 36px side padding on desktop and 19px on mobile.
  The homepage has the illustrated lead; other pages do not.
- Introduction: the church engraving, a soft vertical divider, a bold lead, and prose. Use
  `assets/church.png` at 254 by 217 with a transparent background. Do not redraw it.
- Service directory: two columns with bold labels and regular descriptions, stacking at 580px.
- Spacing: homepage paragraphs and services use 7px, stacked services 9px, section margins 25px,
  and standalone content links 22px. Information pages use 1em paragraphs, 1.25em services,
  2em sections, and 22px standalone links. The homepage body class is `home`; the other pages
  use `document`.
- Print: remove navigation and the paper colour.

## Pages

- The masthead links to `index.html`. Article titles are headings, not links.
- Every page has the same navigation: Home, Mission, Hosting, Reference, Apply. The current page
  carries `aria-current="page"` for assistive technology and looks the same as the other links.
- `reference.html` is the reading index. Add new articles there.
- `apply.html` is a holding page. Applications are not open and no signup endpoint is linked.
- The footer repeats Reference, Apply, and Contact. Contextual links stay within articles.
- There is no sidebar, sticky header, hamburger, or JavaScript.

## Copy rules

- Use plain hyphens, not em dashes.
- Write gemini lowercase in prose.
- Use "Private email" on the homepage and "zero-access encryption" in explanatory pages. Do not
  imply end-to-end encryption.
- Explain member-held keys, pseudonymous applications and endpoint risks in correspondence and
  security pages. Do not promise absolute anonymity or universal security superiority. Keep
  stored-mail protection distinct from transit, metadata and endpoint risks. Explain the role
  of OpenBSD, native services, Rust and modest infrastructure in security and affordability
  without implying proof of security or verified cost savings. Compare competitors only with
  dated, verifiable, like-for-like evidence. The £4 per mailbox figure assumes all ten
  Organisation mailboxes are in use.
- Kyriakon Press is coming soon. The homepage labels the service Passwords and describes existing
  encrypted password-store hosting.
- Kleio is in early development and not available. Discuss it only in `passwords.html` and other
  supporting pages, and do not call it recommended or available.
- Planned pricing: Standard account £20 per year, Organisation account £40 per year. Both
  include a Kyriakon subdomain and the option of one member-owned external domain. Keep the
  homepage membership section short: two price lines, the domain sentence and the supported
  membership paragraph. Do not repeat the closed-application notice there.
- Hosting carries the detailed planned allowances: one personal mailbox or up to ten personal
  or shared mailboxes, 5 GB and 20 active aliases per mailbox, excluding the primary address.
  Organisation also includes up to ten internal receive-only distribution addresses, delegated
  administration and publishing. Managed private instances appear on Hosting only, by arrangement.
  Supported membership is access to either account, not a third service tier.
- Clearly mark unimplemented features as planned, preserve the new-mail-only shared-mailbox
  confidentiality boundary, and do not advertise shared password repositories before Kleio.
  See the approved membership direction in infrastructure Wayfinder #1322 and release gate #1331;
  the old cross-repo tier terminology is awaiting reconciliation.

## Files

| File | Purpose |
|---|---|
| `index.html` | Homepage |
| `mission.html` | Proposed charitable purposes and governance |
| `hosting.html` | Hosting and membership, including supported membership |
| `reference.html` | Reading index |
| `apply.html` | Application holding page |
| `correspondence.html`, `publishing.html`, `passwords.html` | Service pages |
| `philosophy.html`, `security.html` | Principles and limits |
| `assets/style.css` | The only stylesheet |
| `assets/church.png` | Homepage engraving |
| `assets/favicon.svg`, `assets/favicon.png` | Favicon |
| `hosting/index.gmi` | Gemini capsule copy of the old hosting page |

- Draft comparison.html and docs/comparative-claims.md: keep page unlinked and outside sitemap pending infra #1340/#1341 and #1261 review, implementation evidence and current price check.

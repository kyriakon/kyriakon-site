# Kyriakon.net website - plan and decisions

Status: prelaunch site, live on the OpenBSD box.

## Decisions

- The site is plain HTML and one stylesheet, `assets/style.css`. There is no build step, no Node,
  and no Tailwind. This replaced the Tailwind splash page and its card layout.
- Pages: `index.html`, `mission.html`, `hosting.html`, `reference.html`, `apply.html`,
  `correspondence.html`, `publishing.html`, `passwords.html`, `philosophy.html`, and
  `security.html`.
- Brand: the Chi-Rho `☧` as a text glyph, crimson, bold, scaled 1.25 on the x axis. The favicon
  is `assets/favicon.svg`, with `assets/favicon.png` as a fallback.
- Colour: paper `#faf7f2`, ink `#1c1a17`, crimson `#7b1e26`, soft rule `#bdb3a8`.
- Type: one serif stack, Iowan Old Style, Palatino, Georgia, Times New Roman. No web fonts.
- Copy: see `DESIGN.md`. Kleio is early-stage and not available. Operator-approved planned
  Standard (£20) and Organisation (£40) accounts both include one own domain; aliases are
  20 active per mailbox. Managed private instance by arrangement on Hosting only. Membership
  implementation and verification are gated by [#1322](https://github.com/kyriakon/kyriakon-infra/issues/1322)
  and [#1331](https://github.com/kyriakon/kyriakon-infra/issues/1331).
- Deployment: the live site is served by OpenBSD `httpd` from
  `/home/www/kyriakon.net/www`, a git checkout of this repo. `/press/` and `/kleio/` already
  redirect to their subdomains. `/hosting/` redirects to `/hosting.html` after the
  `kyriakon-infra` change lands.
- Public copy follows the agreed proposed SCIO objects; purpose and governance are explained on Mission, supported membership on Hosting. No charity registration or programme launch is claimed. Review copy against the final constitution and legal release gates before publication.
- HTML is the current public copy source; Gemini copy is deferred until the website builder integration. `index.gmi` is deleted. `hosting/index.gmi` remains from the previous site, and the
  HTML change does not regenerate it.

## Deploy

1. Deploy the `kyriakon-infra` change that adds the `/hosting/` redirect to `/hosting.html`.
2. Push this repo to `main`.
3. On the box, run `git pull --ff-only origin main` in `/home/www/kyriakon.net/www`. Leave the separate Gemini checkout untouched until website builder integration.
4. Check `/`, `/hosting.html`, and `/hosting/`. The last must return 301 to `/hosting.html`.

## Open decisions

- The meta proposal says the site recommends Kleio (§3, §7). The site does not, because Kleio is
  not available. The proposal needs an edit.
- Reconcile the meta proposal and provisioning specifications with the approved membership direction. The public site retains managed private instances by arrangement, on Hosting only.
- The homepage footer links to the gemini capsule root, and `index.gmi` is deleted. Restore the
  capsule page or remove the link.

## History

The site was previously a Tailwind splash page on GitHub Pages. The live site is now the OpenBSD
box, and the Tailwind files are gone.

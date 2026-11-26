# kyriakon-site

Static marketing site for [kyriakon.net](https://kyriakon.net). It describes private email,
static web hosting, Gemini capsules, and `pass` repositories, run by Orthodox Christians.

The site is plain HTML and one stylesheet. There is no build step and no framework.

## Pages

`index.html` is the homepage. The other pages are `hosting.html`, `information.html`,
`apply.html`, `correspondence.html`, `publishing.html`, `passwords.html`, `philosophy.html`,
and `security.html`.

## Develop

Run `python3 -m http.server 8017` from the repo root, then open
`http://localhost:8017`.

## Deploy

The live site is served by OpenBSD `httpd` from `/home/www/kyriakon.net/www`, which is a git
checkout of this repo. Push to `main`, then run `git pull` in that checkout on the box. Every
tracked file is served, so keep private material out of the repo.

The repo also holds `index.gmi` and `hosting/index.gmi`, which the Gemini capsule serves from a
second checkout. The HTML change does not regenerate them.

## Layout

```
index.html, *.html    the pages
assets/style.css      the only stylesheet
assets/church.png     homepage engraving
assets/favicon.*      favicon
hosting/index.gmi     capsule copy of the old hosting page
index.gmi             capsule homepage
docs/site-plan.md     decisions and deployment notes
DESIGN.md             design system
```

# Consentique homepage demo

Design demo of the proposed Consentique homepage (brand "Option 10": Option 6 colours with Option 4 typography).

- Static site, no build step. Everything is in `public/index.html`.
- Fonts: Archivo and JetBrains Mono (Google Fonts).
- Marked `noindex`; a banner says it is a demo, not the live site.
- Interactive: the consent switch in the hero toggles the sample licence on and off; the footer "Verify a licence" box validates an ID format.

Grey boxes are photo placeholders for real, consented talent. Bracketed text ([Talent name], [Legal entity name]) needs real details.

## Deploy
Render static site: build command `echo "static"`, publish directory `public`.

## LinkedIn brand kit
`public/linkedin/` holds the LinkedIn assets (logo, company cover, founder banner, posts, carousel, link image), each with a Download PNG button that exports at upload size.
It is deployed as a second Render static site whose build step copies the founding-contributor portraits from consentique.com into `public/img/`, so the export can embed them.
The company cover is the exception: its three photos are fixed files in `public/linkedin/cover/`, so a rebuild cannot change who it shows.

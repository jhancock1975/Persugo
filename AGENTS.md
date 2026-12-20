# Agent instructions for Persugo

## Project Gutenberg material

The app ships worldwide on the App Store, so every rule below applies to any Project Gutenberg text, audio, image or video used in it.

- **Only use works from `docs/gutenberg-public-domain-media.csv`.** That list keeps only works Gutenberg marks "Public domain in the USA." where every credited person (author, translator, illustrator, editor, contributor, narrator) died in 1955 or earlier, so they are public domain in all life + 70 countries. Don't add a work outside it without the same check, and record why in the commit.
- **Credits on the edition count, not just the author.** A public-domain novel in a translation by someone who died after 1955 is not usable. The same goes for illustrations and cover art: use them only if the illustrator is credited and passes the death-year check.
- **No death year means not usable.** "Anonymous", "Various", or a missing death date fails the check unless someone verifies it by hand and writes down the evidence.
- **Strip all Project Gutenberg branding before shipping.** Remove the PG header, footer and license text from every file, and never use the name "Project Gutenberg" in the app, its App Store listing or its marketing. "Project Gutenberg" is a trademark; distributing their branded files in a paid product triggers a 20% royalty on gross profits. A plain "text from public-domain sources" credit is fine.
- **Never fetch from gutenberg.org at runtime.** They block automated traffic. Download once (via the offline catalog `https://www.gutenberg.org/cache/epub/feeds/` or a mirror), clean the files, and ship or self-host them.
- **Countries with longer terms.** Mexico (life + 100), Côte d'Ivoire (99), Jamaica (95), Colombia (80) and a few others go beyond life + 70. Before release, either exclude those storefronts or restrict titles there to creators who died early enough for that country's term.
- **Re-run the check when refreshing the list.** Rebuild from the latest offline catalog and move the cutoff year forward by one each January (1955 for 2026, 1956 for 2027).

Details and counts: `docs/gutenberg-public-domain-media.md`.

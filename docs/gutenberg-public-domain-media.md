# Project Gutenberg works safe to use in a worldwide app

The list itself is [gutenberg-public-domain-media.csv](gutenberg-public-domain-media.csv): 50,312 works, sorted by popularity, each with a link to its Gutenberg page and a direct link to its HTML edition and/or a count of its audio files.

Built from Project Gutenberg's official offline catalog (`rdf-files.tar.bz2`, dated 2026-11-15), not by crawling the site.

## What made the cut

A work is on the list only if all of these are true:

1. Gutenberg marks it **"Public domain in the USA."** (861 works marked "Copyrighted" are out.)
2. It has an **HTML edition, audio, or video**.
3. **Every person credited on it** (author, translator, illustrator, editor, contributor, narrator) has a known death year of **1955 or earlier**. That makes it public domain in every "life + 70 years" country as of 2026-01-01, which covers the EU, UK, Australia, Japan and most App Store markets, not just the US.

| Result | Works |
|---|---|
| On the list (safe worldwide under life + 70) | 50,312 |
| Left out: someone credited died after 1955 | 11,362 |
| Left out: a credited person has no death year, or no one is credited ("Anonymous", "Various") | 17,037 |
| Left out: still under copyright | 861 |
| Left out: no HTML, audio or video | 256 |

By media: 49,842 HTML only, 417 HTML + audio, 53 audio only. No video made the cut; Gutenberg has only 8 video items, and none passed the death-year test.

## Things to know before shipping

- **Strip the Project Gutenberg name and license from anything you display.** The text is public domain, but "Project Gutenberg" is a trademark. Their license says that if you distribute their files with the trademark in a product you charge for, you owe them 20% of gross profits. Remove the PG header and footer from each HTML file and don't use their name in the app or its marketing, and that obligation goes away. Crediting the source in a plain-text sense ("text from public-domain sources") is fine.
- **Don't hit gutenberg.org from the app.** They block automated traffic and ask heavy users to use a mirror. Download once, clean the files, and ship or host your own copies.
- **A few countries go beyond life + 70.** Mexico (life + 100), Côte d'Ivoire (99), Jamaica (95), Colombia (80) and some others protect works longer. To be strict, either exclude those App Store storefronts or filter the list to death years further back (for example 1925 or earlier clears life + 100).
- **The 28,399 left-out works aren't necessarily unusable.** Many are fine in the US, and many "unknown death year" ones are old anonymous works. They'd each need a manual check, or the app could limit those titles to the US storefront.
- **Cover images and illustrations** follow the same rule only when the illustrator is credited; check that edition's credits before shipping its images.

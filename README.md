# The Ultimate Guide to Biche Club: GitHub version

This is the GitHub Pages copy of the site, set up so search engines and AI answer engines can read it. It looks the same as the preview version, plus a new Chapter 13, "Questions fréquentes".

## Before you upload: replace pillowchair
Your GitHub username appears in 3 files. Use find-and-replace on `pillowchair` in:
- `index.html` (canonical link, social-sharing tags and structured data)
- `robots.txt`
- `sitemap.xml`

If you name the repository something other than `biche-club`, replace `biche-club` in those same lines too.

## Publish
1. Create a **public** repository named `biche-club`.
2. Upload everything in this folder: `index.html`, `robots.txt`, `sitemap.xml`, `README.md` and the `images/` folder.
3. **Settings → Pages →** Deploy from a branch → `main` / root → Save.
4. After a minute or two the site is live at `https://pillowchair.github.io/biche-club/`.

## Help search engines find it
- Add the site to **Google Search Console** and **Bing Webmaster Tools** (both free), and submit `sitemap.xml` in each.
- Put the link in your **Whatnot profile**, **Instagram bio** and posts. Links from other sites help the most.

## What's different from the preview version
- The archive cards are written directly into the page, so every crawler can read them.
- Structured data (schema.org) describes the guide (Article), the Q&A (FAQPage) and Pillowchair's Archive (ItemList).
- Title, description and social-sharing tags are included.
- New Chapter 13, "Questions fréquentes": 11 plain-language Q&As.
- `robots.txt` and `sitemap.xml` are added.

## Adding a new sold piece (PA-007 …)
In `index.html`, find one complete `<div class="acard rv" …> … </div>` block inside `<div class="cards" id="cards">`. Copy it, and change the number, photo path, stone, original part, restyle, marks, attribution and city. Add the photo to `images/`. Also:
- add the city to "Where the Biches live"
- add a matching entry to the `ItemList` in the structured-data block at the top of the file
- update `<lastmod>` in `sitemap.xml`

## Image note
The Givre, Intemporelles and Madrid images come from Nelly Biche de Bère's own archive. They're credited on the page. Ask for her permission before the site goes public.

# Shervin Semsarzadeh & Arash Ahmadi — standalone GitHub campaign

This standalone site is ready for GitHub Pages. Upload `index.html` and the full `assets/` directory to the root of a repository and enable GitHub Pages (Deploy from branch, main, root). No server build, API key, external font, CDN or package installation is required.

## Included

- 15 distinct English campaign posters, full-size PNG + WebP mobile thumbnails
- 1 corrected Persian cover poster, full-size PNG + WebP mobile thumbnail
- 2 original JPEG photographs: `original_shervin.jpeg` and `original_arash.jpeg`
- 1,500 distinct prepared English X texts in `assets/posts.js`
- Responsive `index.html` with filters, random text selection, copy, compose/reply/quote actions, search, case information and source links

## Counts

Normal (1,000): 400 Direct, 300 Reply (180 List 1 + 120 List 2), 300 Quote (all List 1).
Premium (500): 200 Direct, 150 Reply (90 List 1 + 60 List 2), 150 Quote (all List 1).
All 1,500 texts now explicitly include both full names — **Shervin Semsarzadeh** and **Arash Ahmadi** — in the message body, not merely in hashtags. All Normal Direct/Reply texts are 271–280 characters. Normal Quotes are within 280 effective X characters, counting the source URL as X’s standard 23-character short link plus one separating newline. The site appends one newline before the quote URL in both its Copy and Open in X actions.

All 20 List 1 links and 22 List 2 links were included exactly as supplied by the campaign organizer; their content was not individually verified by this packaging process. Quote uses the original post URL as a link in the prepared X text. X's interface, login requirements and intent handling may change.

## Accuracy and verification

Iran Human Rights documented both death sentences. Recent social-media claims that Branch 9 of the Supreme Court upheld the sentences were not independently substantiated in the records available during preparation. No independently verified execution date is represented. Allegations of physical abuse, coercion and medical neglect are attributed to rights reporting, not stated as judicially proven facts.

## Use and limitations

- To post: use Copy or Open in X and review before submission. This site never posts automatically.
- To reply: the site supplies the source status ID to X's intent composer; if the mobile X client ignores this field, open the Original source link and reply manually.
- To quote: the original X post URL is appended to the prepared text so X may display it as a quote card after submission, subject to X behavior.
- Used-text tracking is local to your browser (localStorage); it is not shared across visitors or devices.
- The random control uses the browser's secure random source when available; the initial selection is not fixed or seeded across visitors.
- This is a standalone package; it does not contain a master-index return button. When integrating into a master index, add exactly one floating red `بازگشت به فهرست اصلی` link targeting `../../index.html`.

## Visual assets

Each full-size English poster is `assets/poster_en_XX.png`. Thumbnail `assets/poster_en_XX_thumb.webp` allows faster mobile loading. The Persian image is `assets/poster_fa_cover.png`. The two JPEGs are genuine input photographs; the posters are artistic renderings.

## Revision 2 — full-name audit (December 3, 2026)

Audited all 1,500 messages and corrected 799 Normal posts where one or both full names appeared only as a hashtag or were abbreviated to first names. This revision keeps all original source links, poster assets, text IDs, Normal/Premium counts, source-list allocations and design unchanged. No campaign texts are repeated.

## Revision 3 — Persian poster gallery visibility (December 3, 2026)

The Persian poster was always packaged as `assets/poster_fa_cover.png` and displayed in the hero. It is now ALSO displayed as the first, clearly identified card in the downloadable poster gallery, with full-size preview and PNG download. All 15 English posters, the two real photos, and all 1,500 X texts are unchanged from v2.

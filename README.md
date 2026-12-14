# Harbour Media Co. website

The one-page site for https://www.harbourmediaco.com, deployed on Cloudflare.

- `index.html`: the whole page (styles, content and scripts)
- `img/`: photos (`full/` for the viewer, `thumb/` for the grids), logos and the share image
- `video/`: videos that play on the page
- `_redirects`: sends old Squarespace page addresses to the matching section
- `_headers`: caching for images and videos
- `robots.txt`, `sitemap.xml`: for search engines

To change the home page highlights, edit the `HL` list in `index.html`.
To connect the contact form, set `FORM_ENDPOINT` in `index.html` to the Formspree form address.

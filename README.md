# bluemindmi.com

The public website for BlueMind Therapy. Static HTML with no framework: the page bodies in
`src/pages/` are built into the root `*.html` files by `tools/build.py`, and GitHub Pages serves
the root of `main`.

## Edit a page

1. Edit the page body in `src/pages/<page>.html`. The shared header, footer, icons and center
   cards live in `tools/build.py`.
2. Run `python3 tools/build.py` (Python 3, no packages needed).
3. Commit the result and push `main`. The root `*.html` files are what gets served; a push
   republishes within a minute.

Addresses, phone numbers and emails are in one place: the `ORG` and `CENTERS` tables at the top
of `tools/build.py`. Change them there and rebuild.

Photos: drop files into `photos/` (see `photos/README.md`).

## DNS

DNS changes go only through `tools/godaddy_dns.py`, with a short lived token limited to
Domains & DNS, and only after `--backup`.

This repository is public and every file in it is served, so nothing private belongs here.

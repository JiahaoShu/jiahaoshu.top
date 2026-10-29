# Jiahao Shu's personal website - Vercel mirror

Public site: https://www.jiahaoshu.top/

The primary content source is [JiahaoShu/JiahaoShu.github.io](https://github.com/JiahaoShu/JiahaoShu.github.io). Make changes there first, then use its `tools/sync_site.py` helper to copy the public website files into a clean checkout of this repository. Review, commit, and push the changes here for Vercel deployment. See the primary repository's README for the complete maintenance process.

The website is static HTML, CSS, JavaScript, and images. No package installation or build step is required. Preview locally with `python -m http.server 8765 --bind 127.0.0.1`.

`vercel.json` defines the production security headers. After publishing, check that both the live content and these headers have updated. The matching GitHub Pages site uses the HTML Content Security Policy; GitHub Pages does not apply Vercel's response-header configuration.

Last updated: October 2026.

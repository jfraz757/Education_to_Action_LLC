[![Education to Action Logo](Gold_Logo.png)](https://educationtoaction.net)

# Education to Action LLC

The website of Education to Action, live at [educationtoaction.net](https://educationtoaction.net). It is plain HTML, CSS and a little JavaScript, hosted on GitHub Pages, and it replaced an earlier Wix site at education2action.com.

Education to Action is built on a simple belief: knowledge without action changes nothing. Running our own site applies that belief to the infrastructure behind the work. It's faster, cleaner, and no longer behind a platform we don't own.

## What's here

| File | What it is |
|---|---|
| `index.html`, `services.html`, `projects.html`, `impact.html`, `Joe_Frazier.html` | The five pages |
| `style.css` | Styles for every page |
| `stats.js` | Fills in live counts from The People's Ledger and CandidateVoice. It uses only their public keys, and the number written in the HTML shows if a request fails |
| `sitemap.xml`, `robots.txt` | For search engines |
| `CNAME` | Points GitHub Pages at the custom domain. Don't delete it |

## Updating the site

1. Edit the files, then preview them: `python -m http.server 8080 --bind 127.0.0.1` and open http://localhost:8080
2. If you changed `style.css`, raise the number in `style.css?v=2` on all five pages, or visitors may keep seeing the old styles
3. If you changed a page, update its date in `sitemap.xml`
4. Commit the files you changed by name and push to `main`. GitHub Pages publishes them automatically

## Acknowledgements

- [Claude.ai](https://claude.ai): project documentation and technical guidance
- [Favicon.io](https://favicon.io): the site favicon
- [Readme.so](https://readme.so): the first version of this README

## Author

Joe Frazier: [GitHub](https://github.com/jfraz757), [LinkedIn](https://www.linkedin.com/in/jfraz1/). Strategic ops leader bridging social equity and tech, and a Code Louisville participant building skills in Python, SQL, and Git.

## License

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to share and adapt this work with attribution, but it may not be used for commercial purposes.

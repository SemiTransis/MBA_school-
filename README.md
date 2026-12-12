https://semitransis.github.io/MBA_school-/

MBA School
Independent, non-accredited business learning directory. No dependencies or build step.

## Run locally
From this folder, run `python -m http.server 8000` (Windows: `py -m http.server 8000`), then open http://localhost:8000. Do not double-click index.html for the modular version, since ES modules require HTTP in many browsers.

## Edit
- `js/courses.js`: curriculum, school links, creator coffee URL. IDs must remain stable for progress tracking. Course data is trusted local content; escape/sanitize if importing external data.
- `js/app.js`: filters, search, bookmarks, local progress, theme.
- `css/style.css`: colors, responsive layout, motion.
- `index.html`: landing page and sections. Update static statistics if adding courses.

Set `config.coffeeUrl` to your actual Buy Me a Coffee creator page. Until then the link goes to the platform homepage, not a payment account.

## Publish
Upload the contents of this folder to a GitHub repository. In Settings → Pages choose Deploy from a branch, main, / (root), Save. The site URL will appear in Pages once deployment succeeds. Alternatively upload to any static web host.

## Notes
26 resources, seven subjects and five institution directories. Course labels and links mostly follow the supplied list; external links and availability have not been independently verified. Corporate Finance links were incomplete so the CFI homepage is used. The Principles of Microeconomics entry uses MIT as the provider because the supplied playlist was labeled both Wharton and MIT. The incomplete valuation URL was replaced by the full supplied URL. Progress and bookmarks are browser-local, not synced across devices. External providers may charge for access or credentials. No university affiliation or degree is claimed.
](https://semitransis.github.io/MBA_school-/

# MBA School

**Learn business. Build something.**

MBA School is an independent, self-paced business education platform that brings together curated learning resources from leading universities and startup educators. It is designed for students, professionals, aspiring entrepreneurs, and lifelong learners.

## Features

- 26 curated learning resources across 7 business disciplines.
- 5 learning libraries from leading educational institutions.
- Course search and subject filters.
- Saved courses and learning progress tracking.
- Light and dark themes.
- Responsive website design.
- Buy Me a Coffee support integration.

## Technologies

- HTML5
- CSS3
- JavaScript (ES modules)
- GitHub Pages

## Project Structure

```text
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   └── courses.js
└── README.md
```

## Run Locally

Clone the repository, open the project folder in VS Code, and launch `index.html` using a local web server such as the Live Server extension. Alternatively, with Python installed, run the following command from the project folder:

```bash
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Support

If you find MBA School valuable, consider [buying me a coffee](https://buymeacoffee.com/harshanm37n). Your support helps maintain the platform and expand its learning resources.

## Disclaimer

MBA School is an independent educational resource library, not an accredited MBA or an official university program. External resources may change or charge for access or certificates.

## Creator

Harsha N M

*Stay Curious. Keep Building.*
)

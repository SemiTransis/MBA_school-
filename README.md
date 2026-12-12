# MBA School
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

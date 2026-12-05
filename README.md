# Team Avitar Motorsports — Website

Official website for **Team Avitar Motorsports** (VIT Bhopal), the student team competing in **BAJA SAEINDIA**. The site introduces the team, showcases our all-terrain vehicle (ATV) in an interactive 3D viewer, and provides a portal sign-in and sponsors page.

Built with plain HTML, CSS and JavaScript. No build step or framework required.

## Pages

| File | Description |
|------|-------------|
| `index.html` | Home page: hero section, "About Our Team", and a "Join Us" section. Navigation includes an About Us dropdown, Login / Guest and Sponsors links. |
| `atv.html` | "About Our ATV": interactive 3D model of the vehicle (via Google's `<model-viewer>`) and a six-card explorer for the engineering subsystems. |
| `login.html` | Team portal sign-in (with guest access) and a sponsors section with a "Become a Sponsor" contact link. |

### ATV subsystems covered on `atv.html`

1. Roll Cage & Chassis
2. Suspension
3. Powertrain
4. Steering & Braking
5. CAD & Simulation
6. Fabrication

## Project structure

```
.
├── index.html
├── atv.html
├── login.html
├── README.md
├── gallery/              # Subsystem photos used by atv.html
│   ├── 1roll.png
│   ├── 2sus.png
│   ├── 3pow.png
│   ├── 4ste.png
│   ├── 5cad.png
│   └── 6fab.png
├── CAD/                  # 3D model used by atv.html
│   └── avitar-atv.glb
├── backgrounds/          # Background images used by index.html
│   ├── backgrnd.jpeg
│   └── backabout.jpeg
└── logos/                # Sponsor logos used by login.html
    ├── ansys.png
    ├── fusion360.png
    └── solidworks.png
```

> The three HTML pages stay in the root folder and load everything else using relative paths such as `gallery/1roll.png` and `CAD/avitar-atv.glb`. If you move or rename a folder, update the matching paths in the HTML files.

## Running locally

The `.glb` model may not load when a page is opened directly from the file system (`file://`), so use a small local server.

**Option 1: Python**

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

**Option 2: VS Code**

Install the *Live Server* extension, right-click `index.html` and choose **Open with Live Server**.

## Deploying with GitHub Pages

1. Go to the repository's **Settings → Pages**.
2. Under **Source**, select the `main` branch and the `/ (root)` folder.
3. Save. The site will be live at `https://<username>.github.io/<repo-name>/` after a minute or two.

## Notes and known limitations

- **Login is a front-end demo only.** `login.html` does not authenticate against any server; any entered credentials or the guest button simply redirect to the home page. Do not use it to protect real data.
- **Sponsor logos.** If a logo file in `logos/` is missing, `login.html` shows the sponsor's name as text instead. Sponsors are edited in the `sponsors` list near the bottom of `login.html`.
- **External dependencies loaded from the internet:** Google `<model-viewer>` (`atv.html`) and Google Fonts (`login.html`). An internet connection is needed for the 3D viewer and custom fonts.

## Contributing

1. Pull the latest changes: `git pull origin main`
2. Create a branch: `git checkout -b your-feature-name`
3. Make and commit your changes: `git commit -m "Describe your change"`
4. Push the branch: `git push -u origin your-feature-name`
5. Open a pull request on GitHub for review.

## Contact

For sponsorship enquiries: [teamavitar@vitbhopal.ac.in](mailto:teamavitar@vitbhopal.ac.in?subject=Sponsorship%20Enquiry)

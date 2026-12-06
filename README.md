# Team Avitar Motorsports — Website

Official website for **Team Avitar Motorsports (VIT Bhopal)**, the student team competing in **BAJA SAEINDIA**.

The website introduces the team, showcases our All-Terrain Vehicle (ATV) through interactive 3D models, presents the engineering subsystems, and provides a team portal sign-in and sponsors section.

Built using HTML, CSS, and JavaScript. No build tools or frameworks required.

## Pages

| File | Description |
|---|---|
| `index.html` | Home page featuring the hero section, About Our Team, and Join Us section. Navigation includes an About Us dropdown, Login / Guest, and Sponsors links. |
| `atv.html` | About Our ATV page featuring an interactive 3D vehicle viewer and a six-card engineering subsystem explorer. |
| `dashboard.html` | Season dashboard (competition countdown, funding and build-progress charts) plus an H-ATV06 overview tab. Linked from the Dashboard item in the navigation. |

## ATV Subsystems

The ATV page covers six major engineering subsystems:

1. Roll Cage & Chassis
2. Suspension
3. Powertrain
4. Steering & Braking
5. CAD & Simulation
6. Fabrication

## Project Structure

```text
.
├── index.html
├── atv.html
├── dashboard.html
├── README.md
│
├── gallery/                  # Subsystem images used by atv.html
│   ├── 3pow.png
│   ├── 4ste.png
│   ├── 5cad.png
│   └── 6fab.png
│
├── CAD/                      # ATV and subsystem 3D models
│   ├── avitar-atv.glb
│   ├── rollcage.glb
│   └── suspension.glb
│
├── backgrounds/              # Background images used by index.html and dashboard.html
│   ├── backgrnd.jpeg
│   ├── backabout.jpeg
│   └── dashboard-bg.jpg
│
└── logos/                    # Sponsor logos used by login.html
    ├── ansys.png
    ├── fusion360.png
    ├── solidworks.png
    └── gm.png
```

## Asset Paths

All three HTML files are located in the root directory.

Use relative paths to access images, backgrounds, logos, and 3D models.

Examples:

- Subsystem image: `gallery/3pow.png`
- ATV 3D model: `CAD/avitar-atv.glb`
- Roll Cage 3D model: `CAD/rollcage.glb`
- Suspension 3D model: `CAD/suspension.glb`
- Home background: `backgrounds/backgrnd.jpeg`
- About section background: `backgrounds/backabout.jpeg`
- Dashboard background: `backgrounds/dashboard-bg.jpg`
- Sponsor logo: `logos/gm.png`

If any file or folder is renamed or moved, update its corresponding path in the HTML files.

## Running Locally

The `.glb` 3D models may not load correctly when opening HTML files directly using `file://`. Run the website through a local development server instead.

### Option 1: Python HTTP Server

Make sure Python is installed, open a terminal in the project directory, and run:

```bash
python -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000
```

### Option 2: VS Code Live Server

1. Install the **Live Server** extension in VS Code.
2. Open the project folder.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

## Deploying with GitHub Pages

The website can be hosted for free using GitHub Pages.

1. Push the project files to a GitHub repository.
2. Open the repository's **Settings**.
3. Navigate to **Pages**.
4. Under Build and Deployment, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` directory.
6. Click **Save**.

After deployment, the website will be available at:

```text
https://<username>.github.io/<repository-name>/
```

Allow a few minutes for the initial deployment.

## Notes & Limitations

- **Login System:** The login page is currently a front-end demonstration. It does not provide server-side authentication or secure access control. Entered credentials and guest access simply redirect users to the home page.
- **Sponsor Logos:** Sponsor logos are stored in the `logos/` directory. If a logo is unavailable, the website displays the sponsor's name as text.
- **3D Models:** The interactive 3D viewer uses Google's `<model-viewer>` component.
- **External Dependencies:** Google `<model-viewer>` and Google Fonts are loaded externally. An internet connection is required for these resources to work.
- **File Size:** Large `.glb` models may take additional time to load, depending on the model size and internet connection.

## Editing the Dashboard

The dashboard figures are sample data. To update them, open `dashboard.html` and edit the values under `EDIT YOUR DATA HERE` (funding target, funds received, amount spent, subsystem progress and competition date).

## Contributing

Contributions and improvements are welcome.

1. Clone the repository or pull the latest changes:

   ```bash
   git pull origin main
   ```

2. Create a new branch:

   ```bash
   git checkout -b your-feature-name
   ```

3. Make your changes and commit:

   ```bash
   git add .
   git commit -m "Describe your changes"
   ```

4. Push your branch:

   ```bash
   git push -u origin your-feature-name
   ```

5. Open a Pull Request on GitHub for review.

## Contact

For sponsorship enquiries:

**Team Avitar Motorsports — VIT Bhopal**

Email: [teamavitar@vitbhopal.ac.in](mailto:teamavitar@vitbhopal.ac.in?subject=Sponsorship%20Enquiry)

---

*Designed and developed by Team Avitar Motorsports, VIT Bhopal.*

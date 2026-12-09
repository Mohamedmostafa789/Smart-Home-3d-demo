# Smart Home 3D Live Simulation

Interactive, 100% self-contained 3D WebGL smart home marketing simulation built for demonstrating a complete Home Assistant local smart home system:

- **8 Smart Zones & 41 Independent Lighting Relays**: Living Room, Dining Room, Kitchen, Corridor, First Bedroom, Second Bedroom, Bathroom, and Toilet.
- **All 4 Control Channels**: Smartphone dashboard, Wall-mounted control tablet, Smart TV dashboard with simulated live IP cameras (`CAM01` / `CAM02`), and Amazon Alexa voice control.
- **Local Network & Offline Resilience**: Includes an Internet Online/Offline toggle and 3D signal flow animation demonstrating instant local control even without internet.
- **One-Click Client Presentation**: Automated 6-step guided marketing demo with English and Arabic (`EN / عربي`) support.

## GitHub Pages Deployment

Pushing to the `main` branch automatically triggers `.github/workflows/deploy-pages.yml` and publishes `index.html` to GitHub Pages.

In your GitHub repository:
1. Go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main` — your live 3D demo will be published at `https://<your-username>.github.io/<your-repo>/`.

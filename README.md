# NoteFlow Website

This directory contains the static website files for NoteFlow, specifically designed to be hosted on GitHub Pages or any other static file hosting service.

## Files Included

- `index.html`: The main landing page/dashboard for NoteFlow, featuring a modern, responsive design to showcase the app.
- `privacy.html`: The comprehensive Privacy Policy page, required by app stores (Google Play) for data safety and compliance.
- `delete-data.html`: A dedicated page explaining how users can delete their accounts and associated data. Also a requirement for compliance.
- `app-ads.txt`: The Authorized Digital Sellers declaration file, required by Google AdMob to verify ownership of the app and authorized ad sellers.

## Deployment Instructions

### Hosting on GitHub Pages

1. **Create a Repository:** If you don't already have one, create a new repository on GitHub (e.g., `noteflow-website`).
2. **Upload Files:** Upload all the files inside this `website` folder to the root of that repository.
3. **Enable GitHub Pages:**
   - Go to your repository's **Settings**.
   - Navigate to the **Pages** section on the left sidebar.
   - Under **Build and deployment**, select `Deploy from a branch`.
   - Under **Branch**, select `main` (or `master`) and save.
4. **Access Your Site:** After a few minutes, your site will be live at `https://<your-username>.github.io/<repository-name>/`.
5. **Update App Settings:** Once your site is live, make sure to update your Google Play Console and AdMob settings with the new URLs for your Privacy Policy and `app-ads.txt`.

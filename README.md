# Unified Mentor — ML Analytics Dashboard

A responsive, multi-page Machine Learning Analytics Dashboard UI created with HTML, Tailwind CSS CDN, Google Fonts, and Material Symbols.

## Pages

- Login (`index.html`)
- Dashboard Overview
- Dataset Management
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Models
- Model Evaluation
- Prediction Dashboard
- Reports & Export
- Settings

## Run locally

Open `index.html` in a browser, or use a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on GitHub Pages

1. Create a new public GitHub repository.
2. Upload all files from this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/(root)` folder, then save.
6. Wait for the deployment to finish.

Your URL will look like:

```text
https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
```

## Notes

- This is a front-end UI demo. Login and analytics controls do not connect to a backend or ML service.
- The project uses CDN-hosted Tailwind CSS, Google Fonts, Material Symbols, and some externally hosted images, so an internet connection is required for full styling and assets.

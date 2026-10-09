# Aamika Power Solutions — Rooftop Solar Website

## Vercel Deployment Instructions

### Why Vercel gave 'Page Not Found (404)':
Vercel looks specifically for `index.html` at the root of your GitHub repository.
If the file is named `aamika_power_solutions_demo.html` or placed inside a subfolder, Vercel cannot find the default homepage.

### Correct Folder Structure in GitHub:
```
your-github-repo/
├── index.html          <-- (Must be named index.html in the root)
├── vercel.json         <-- (Vercel routing config)
└── images/             <-- (Images folder at root)
    ├── 01_hero_solar_rooftop_kerala.jpg
    ├── 02_project_kanhangad_3.3kw_flat_roof.jpg
    ├── 03_project_nileshwar_5.5kw_sloped_roof.jpg
    ├── 04_project_kasaragod_12kw_commercial.jpg
    ├── 05_project_uppala_4.4kw_pergola_roof.jpg
    └── 06_project_cheruvathur_5.0kw_home_rooftop.jpg
```

### Steps to Deploy on Vercel:
1. Extract this zip file.
2. In your GitHub repository, ensure `index.html`, `vercel.json`, and the `images/` directory are in the **main root** (not inside a subfolder).
3. Go to [Vercel Dashboard](https://vercel.com/dashboard).
4. Click **Add New...** -> **Project** -> Import your GitHub repository.
5. In the project settings:
   - Framework Preset: **Other**
   - Root Directory: `./` (leave default)
   - Build & Output Settings: (leave blank / default)
6. Click **Deploy**.
7. Your solar website will be live in 10 seconds!

# Harish G — HTML, CSS & JavaScript Portfolio

This is a separate, framework-free version of the portfolio. It does not use React, JSX, npm, or a build step.

## Run locally
1. Extract this ZIP file.
2. Open the `harish-portfolio-html` folder.
3. Open `index.html` in Chrome, or use the VS Code Live Server extension.

## Folder structure
- `index.html` — page content and SEO metadata
- `css/style.css` — layout, colors, effects, and responsive breakpoints
- `js/script.js` — mobile menu, reveal animations, active navigation, and footer year
- `assets/images/` — put your profile photo and project screenshots here
- `assets/resume/` — put your resume PDF here

## Personalize before publishing
1. Replace the HG photo placeholder in `index.html` with your own photo:
   `<img src="assets/images/harish-profile.jpg" alt="Harish G">`
   Then add the matching CSS for `.profile-placeholder` if needed.
2. Replace `harish@example.com` with your correct email address.
3. Put your resume PDF at `assets/resume/Harish_Resume.pdf`.
4. Update project source-code links to the individual project repositories.
5. Verify education, internship, project descriptions, and skills.
6. Add your own project screenshots to `assets/images/` if desired.

## Deploy
Upload the contents of this folder to a static host such as Vercel, Netlify, or GitHub Pages. For Vercel, choose the project root folder and use the "Other" framework preset; no build command is required and the output directory is `.`.

# Academic Portfolio Website

A responsive academic portfolio starter built with HTML, CSS and JavaScript.

## Files
- `index.html` — website content and sections
- `styles.css` — responsive design and visual styling
- `script.js` — mobile navigation and current year
- `assets/` — place your resume PDF and profile photo here

## Run locally
1. Extract the ZIP file.
2. Open `index.html` in a browser. For development, use the VS Code Live Server extension.

## Personalize before publishing
1. The website has been populated with the details extracted from Rupal Shah's supplied resume. Please verify all details and add any missing institution dates or profile information.
2. Update the About, Experience, Education, Teaching, Research, Projects and Skills sections with accurate information.
3. Replace the `YN` initials placeholder with your profile photo. Easiest option: add `assets/profile.jpg`, then replace the `portrait-placeholder` div in `index.html` with:
   `<img class="profile-photo" src="assets/profile.jpg" alt="Your Name">`
   Add this CSS:
   `.profile-photo{width:100%;height:100%;object-fit:cover;}`
4. Add your actual CV PDF at `assets/resume.pdf`. The Download CV link already points there.
5. The email and phone number from the resume have been added. Add your LinkedIn profile URL if you want it displayed.
6. Remove any sample skills, projects or responsibilities that do not apply to you.

## Publish free with GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a new public repository, for example `academic-portfolio`.
3. Upload the contents of this folder (not the ZIP itself) to the repository root.
4. Open **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
6. After deployment, GitHub will show your public website URL.

Check your website on both mobile and desktop before sharing it with colleges.

## Resume source
The resume supplied for this update was not embedded automatically. Copy it into `assets/` and rename it `resume.pdf` so the Download CV link works.

# OltiPlay Website

Static website for OltiPlay, an iOS tactics board app for ultimate disc players, coaches, and teams.

This site uses plain HTML and CSS only. There is no JavaScript, framework, build tool, `package.json`, or dependency install step.

## Project Files

- `index.html` - Home page
- `privacy.html` - Privacy Policy
- `terms.html` - Terms of Use
- `support.html` - Support page
- `404.html` - Not Found page
- `style.css` - Shared site styles
- `vercel.json` - Vercel static hosting configuration
- `.gitignore` - Files to keep out of Git
- `DEPLOYMENT_CHECKLIST.md` - Deployment checklist

## Local Preview

Run a simple local server from this folder:

```sh
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

The site uses root-relative links, so preview it through a local server instead of opening the HTML files directly.

## Next Steps

### A. Create a GitHub Repository

1. Go to GitHub.
2. Create a new repository named `oltiplay-website`.
3. Keep it empty at first if you plan to upload these files manually.

### B. Upload Project Files to GitHub

1. Upload all project files from this folder.
2. Make sure these files are included:
   - `index.html`
   - `privacy.html`
   - `terms.html`
   - `support.html`
   - `404.html`
   - `style.css`
   - `vercel.json`
   - `.gitignore`
   - `README.md`
   - `DEPLOYMENT_CHECKLIST.md`
3. Commit the files to the main branch.

### C. Import the Repository into Vercel

1. Sign in to Vercel.
2. Choose **Add New Project**.
3. Import the `oltiplay-website` GitHub repository.

### D. Deploy as a Static Site

1. Use the **Other** framework preset.
2. Leave the build command empty.
3. Leave the install command empty.
4. Use `.` as the output directory if Vercel asks for one.
5. Deploy the project.

The `vercel.json` file is already configured for a static site with no build step.

### E. Add Custom Domains

In the Vercel project settings, add:

- `oltiplay.com`
- `www.oltiplay.com`

### F. Configure DNS

Configure DNS records exactly as Vercel shows for both domains. DNS settings depend on your domain provider, so follow the values shown in your Vercel dashboard.

### G. Check URLs After Deployment

After deployment and DNS verification, check:

- `https://oltiplay.com`
- `https://oltiplay.com/privacy.html`
- `https://oltiplay.com/terms.html`
- `https://oltiplay.com/support.html`

## App Store URLs

Use these public URLs in App Store Connect after deployment:

- Privacy Policy URL: `https://oltiplay.com/privacy.html`
- Support URL: `https://oltiplay.com/support.html`

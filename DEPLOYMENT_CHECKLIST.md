# OltiPlay Deployment Checklist

## GitHub Upload Checklist

- [ ] Create a new GitHub repository named `oltiplay-website`.
- [ ] Upload all project files.
- [ ] Confirm `index.html`, `privacy.html`, `terms.html`, `support.html`, `404.html`, and `style.css` are present.
- [ ] Confirm `vercel.json`, `.gitignore`, `README.md`, and `DEPLOYMENT_CHECKLIST.md` are present.
- [ ] Commit the files to the main branch.

## Vercel Deployment Checklist

- [ ] Import the `oltiplay-website` GitHub repository into Vercel.
- [ ] Use the **Other** framework preset.
- [ ] Confirm there is no build command.
- [ ] Confirm there is no install command.
- [ ] Confirm the output directory is `.` if Vercel asks for one.
- [ ] Deploy the project.
- [ ] Open the Vercel preview URL and check the homepage.

## Domain and DNS Checklist

- [ ] Add `oltiplay.com` in Vercel project domains.
- [ ] Add `www.oltiplay.com` in Vercel project domains.
- [ ] Configure DNS at the domain provider exactly as Vercel shows.
- [ ] Wait for Vercel domain verification.
- [ ] Confirm HTTPS is active for both domains.
- [ ] Confirm `https://oltiplay.com` loads the homepage.
- [ ] Confirm `https://www.oltiplay.com` loads the site.

## App Store URL Checklist

- [ ] Use `https://oltiplay.com/privacy.html` as the App Store Privacy Policy URL.
- [ ] Use `https://oltiplay.com/support.html` as the App Store Support URL.
- [ ] Confirm both pages are publicly accessible without login.
- [ ] Confirm both pages include `support@oltiplay.com`.
- [ ] Confirm Privacy Policy content matches the app's actual data practices before submission.

## Final Testing Checklist

- [ ] Check `https://oltiplay.com`.
- [ ] Check `https://oltiplay.com/privacy.html`.
- [ ] Check `https://oltiplay.com/terms.html`.
- [ ] Check `https://oltiplay.com/support.html`.
- [ ] Check a missing URL, such as `https://oltiplay.com/missing-page`, and confirm the 404 page appears.
- [ ] Check navigation links on desktop.
- [ ] Check navigation links on a phone-sized screen.
- [ ] Confirm the site still uses only plain HTML and CSS.

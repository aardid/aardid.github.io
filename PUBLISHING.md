# Publishing the Website

The site is fully static (HTML + CSS + JS, no server needed). Any static hosting service works.
Three practical options are listed below, from easiest to most controlled.

---

## Option 1 — Netlify (recommended, free)

Netlify hosts static sites for free with a custom domain and HTTPS included.

1. Go to [netlify.com](https://www.netlify.com) and create a free account.
2. From the dashboard click **Add new site > Deploy manually**.
3. Drag and drop the entire `personal_academic_website` folder onto the upload area.
4. Netlify assigns a random URL like `https://random-name.netlify.app`. The site is live immediately.
5. To use a custom domain (e.g. `albertoardid.com`):
   - Go to **Site settings > Domain management > Add custom domain**.
   - Buy the domain at any registrar (e.g. Namecheap, Google Domains) and point its DNS to Netlify following the on-screen instructions.
   - Netlify provisions a free HTTPS certificate automatically.

To update the site later, drag and drop the folder again or link Netlify to a GitHub repository for automatic deploys on every push.

---

## Option 2 — GitHub Pages (free, version-controlled)

Good if you want version history and to update via Git.

1. Install [Git](https://git-scm.com) if not already installed.
2. Create a free account at [github.com](https://github.com).
3. Create a new repository named `albertoardid.github.io` (replace with your GitHub username).
4. Open a terminal in the `personal_academic_website` folder and run:

```bash
git init
git add .
git commit -m "Initial publish"
git remote add origin https://github.com/YOUR_USERNAME/albertoardid.github.io.git
git push -u origin main
```

5. Go to the repository on GitHub, then **Settings > Pages > Source: Deploy from branch > main / root**.
6. The site will be live at `https://YOUR_USERNAME.github.io` within a few minutes.

To use a custom domain, add a file named `CNAME` in the root of the project containing only your domain name (e.g. `albertoardid.com`), then configure DNS at your registrar to point to GitHub Pages.

---

## Option 3 — University of Canterbury web hosting

UC provides personal web space for staff. Contact ITS or check the intranet for your allocated path (typically something like `https://www.canterbury.ac.nz/~aar135/`).

1. Connect via SFTP using a client such as [FileZilla](https://filezilla-project.org):
   - Host: the UC SFTP server (check with ITS)
   - Username / password: your UC credentials
2. Upload the entire `personal_academic_website` folder to your allocated web directory.
3. Ensure `index.html` is in the root of that directory.

Note: UC hosting may not support custom domains or HTTPS certificates. Netlify or GitHub Pages are generally preferable for a professional public-facing site.

---

## Keeping the site updated

Regardless of host, the workflow is the same:

1. Edit files locally in `personal_academic_website/`.
2. Test by opening `index.html` in a browser (double-click the file).
3. Re-upload or push to GitHub — the live site updates within seconds to a few minutes.

## Checklist before publishing

- [ ] Replace `img/profile.jpg` with a current headshot if needed.
- [ ] Verify all external links (Google Scholar, ORCID, Cloudbreak) open correctly.
- [ ] Check the site on a phone (resize browser window to ~400 px wide).
- [ ] Confirm contact details (phone, email) are correct in `contact.html` and all footers.

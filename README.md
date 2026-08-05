# Pratham Sagathiya — Portfolio

A single-page portfolio site built with plain HTML, CSS, and JavaScript
(no build step, no dependencies to install).

## Files

- `index.html` — page structure and content
- `styles.css` — design tokens, layout, animations
- `script.js` — scroll reveal, mobile menu, footer year

## Run it locally

Just open `index.html` in a browser — everything is static.

## Deploy for free with GitHub Pages

1. **Create a GitHub account** at https://github.com if you don't have one.

2. **Create a new repository**
   - Click the **+** icon (top right) → **New repository**.
   - Name it `portfolio` (or anything you like). For the classic
     `username.github.io` link, name it exactly `yourusername.github.io`.
   - Set it to **Public**, then click **Create repository**.

3. **Upload the files**
   - On the new repo's page, click **uploading an existing file**.
   - Drag in `index.html`, `styles.css`, and `script.js`.
   - Click **Commit changes**.

   *(Or, using Git from your computer, inside this folder:)*
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```

4. **Turn on GitHub Pages**
   - In the repo, go to **Settings** → **Pages** (left sidebar).
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Under **Branch**, select `main` and folder `/ (root)`, then **Save**.

5. **Get your live link**
   - Wait about 1–2 minutes, then refresh the Pages settings screen.
   - Your site will be live at:
     - `https://yourusername.github.io/portfolio/` (if the repo is named `portfolio`), or
     - `https://yourusername.github.io/` (if the repo is named `yourusername.github.io`)

6. **Update it later**
   - Edit files locally and run:
     ```bash
     git add .
     git commit -m "Update portfolio"
     git push
     ```
   - GitHub Pages redeploys automatically within a minute or two.

## Customizing

- Colors and fonts are all defined as CSS variables at the top of
  `styles.css` under `:root` — change them there to re-theme the whole site.
- Content lives directly in `index.html` — search for your name or a
  section heading to find where to edit.

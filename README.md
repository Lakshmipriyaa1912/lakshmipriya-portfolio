# Lakshmipriya SR – Terminal-style portfolio

Plain HTML, CSS and JavaScript in one file. No build step.

```
index.html
resume.pdf       <- replace with your latest resume (keep the name)
vercel.json
```

## Project images

Each project shows a cover image on top. Save one image per project in the same folder as `index.html`, with these names (.jpg or .png, 16:9 works best, about 1280 x 720):

```
workforce.jpg
nutrimind.jpg
campusconnect.jpg
```

If an image is missing, that project simply shows no picture, so nothing looks broken.

## Changing colors

Open `index.html` and look at the top of the `<style>` section. There is a box labelled **CHANGE COLORS HERE** with the two color lines and ready-made palettes (blue, orange, teal, pink, gold) you can copy in. Save and refresh the browser.

## 1. Fill in what's missing (open index.html in VS Code)

- **GitHub links:** search for `https://github.com/` and replace each with your profile or repo URL. Also change the text `github.com/your-username` in the contact section.
- **Projects stat** in the About section ("3 projects built"): update the number if you add or remove a project.

## 2. Preview

Double-click `index.html`.

## 3. Deploy on Vercel

**With GitHub (recommended):**
1. Create a GitHub repo and upload everything in this folder (so `index.html` is at the top level).
2. Sign in at https://vercel.com with GitHub, click **Add New → Project**, and import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Click **Deploy**. Your site is live at a `.vercel.app` link in about 30 seconds. Every `git push` redeploys it.

**With the CLI (no GitHub):**
```bash
npm install -g vercel
cd lakshmipriya-portfolio-terminal
vercel          # accept the defaults
vercel --prod
```

Change the link name in **Settings → General → Project Name**, or add your own domain in **Settings → Domains**.

# Sunrise Bakery: a deliberately bad SEO website

A test site for SearchuSEO's **Autofix**. It is plain HTML (no build step), so GitHub Pages publishes it as is, and every fix the
autofix makes arrives as a pull request you can read before merging.

The bakery, address and phone number are made up.

## Set it up (about 10 minutes)

1. **Create the repository.** On GitHub, create a new **public** repository named **`<your-username>.github.io`**
   (exactly that name, so the site is served at the root of `https://<your-username>.github.io/`).
   If you already use that name, see "Another repository name" below.
2. **Push this folder:**
   ```
   cd D:\ZenXai\SEO-Agent\worst-seo-site
   git init -b main
   git add .
   git commit -m "Sunrise Bakery: bad-SEO test site"
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. **Turn on GitHub Pages.** Repository → Settings → Pages → Source: **Deploy from a branch** → Branch: **main** / **(root)** → Save.
   After a minute the site is live at `https://<your-username>.github.io/`.
4. **Make a GitHub token** at github.com/settings/personal-access-tokens → *Fine-grained token* → only this repository →
   Permissions: **Contents: Read and write** and **Pull requests: Read and write**. Keep it private (never paste it into a chat).
5. **In SearchuSEO:**
   - Add a website with the domain `<your-username>.github.io`.
   - Website → **Integrations** → **GitHub**: repository `<your-username>/<your-username>.github.io`, your token, branch `main`,
     post address `https://<your-username>.github.io/{slug}.html`, posts folder `blog`, format HTML.
   - Run an **audit** and note the score.
   - Open **Autofix** → pick the GitHub site → **Analyse only** first (shows the plan), then **Run and fix**.
6. **Review and merge** the pull request on GitHub. Pages republishes within a minute or two.
7. **Run the audit again** in SearchuSEO and compare the score with step 5.

### Another repository name

With any other name, Pages serves the site under a folder (`https://<user>.github.io/<repo>/`), which makes page addresses and
repository files line up less cleanly for the autofix. Instead, import the repository into **Netlify** or **Vercel** (free, no
settings needed for plain HTML); they give it its own address at the root. Use that address as the website's domain.

## What is wrong with it (on purpose)

| # | Problem | Where | Can the autofix fix it? |
|---|---|---|---|
| 1 | Missing `<title>` | services | Yes |
| 2 | Duplicate title "Home" | index, about | Yes |
| 3 | Useless titles ("blog-post-1", "Contact") | blog-post-1, contact | Yes |
| 4 | Keyword-stuffed title over 140 characters | page2 | Yes |
| 5 | No meta description | index, about, services, blog-post-1 | Yes |
| 6 | Keyword-stuffed meta description | page2 | Yes |
| 7 | One-word meta description | contact | Yes |
| 8 | No `<h1>` (fake headings made with a styled div) | index, page2, services, contact, blog-post-1 | Yes |
| 9 | Three `<h1>` tags | about | Yes |
| 10 | No subheadings (`<h2>`) | every page | Yes |
| 11 | Images without alt text | every page with images | Yes |
| 12 | Images without width/height | every page with images | Yes |
| 13 | Image file names that say nothing (IMG_0042, DSC00017) | img/ | Manual (renaming breaks links) |
| 14 | No `lang` attribute on `<html>` | every page | Yes |
| 15 | No mobile viewport meta tag | every page | Yes |
| 16 | No `<!doctype html>` | every page | Yes |
| 17 | No canonical link | every page | Yes |
| 18 | **`noindex, nofollow` on the contact page** | contact | Proposed for your approval (risky) |
| 19 | Broken internal links (order, prices, cakes) | index, page2, about | Yes |
| 20 | "click here" / "Read more" link text | index, page2, about, blog-post-1 | Yes |
| 21 | Thin content (under 300 words) | index, services, contact, page2 | Content sections, needs approval |
| 22 | One huge paragraph, no structure | blog-post-1 | Yes |
| 23 | No Open Graph tags | every page | Yes |
| 24 | No Twitter Card | every page | Yes |
| 25 | No structured data (Bakery / LocalBusiness, Article) | every page | Yes |
| 26 | No robots.txt | site | Yes |
| 27 | No sitemap.xml | site | Yes |
| 28 | No llms.txt (AI assistants) | site | Yes |
| 29 | Meaningless page address (`page2.html` for the menu) | page2 | Manual (needs a redirect; GitHub Pages has none) |
| 30 | No security headers | site | Manual (GitHub Pages does not allow custom headers) |

Things the autofix must leave alone, by design: `.github/`, `.env` files, lock files and CI settings.

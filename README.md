# Anish Gurung — Senior Full Stack Java Engineer

Static portfolio: one homepage plus three short posts. No build step. Open `index.html` or serve the folder.

The visual layout started from a template a friend shared. The copy, resume, and posts are mine. His domain file is not in this repo.

## Run locally

```bash
# from this folder
open index.html          # macOS

# or a small server, which is closer to GitHub Pages
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Publish on GitHub Pages

`gh` was not available on the machine that generated this site, so the repo was not created from here. Do this once, from this folder, while logged into the GitHub account you want on the URL.

```bash
# install the GitHub CLI if needed: https://cli.github.com/
gh auth login

gh repo create anish-portfolio-website --public --source=. --remote=origin

git add .
git commit -m "Add portfolio site from resume."
git push -u origin main

gh api -X POST "repos/$(gh api user --jq .login)/anish-portfolio-website/pages" \
  -f build_type=legacy \
  -f source[branch]=main \
  -f source[path]=/
```

GitHub serves the `main` branch from the repository root. The same setting is in the browser: **Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save**.

The site will be:

`https://<your-github-username>.github.io/anish-portfolio-website/`

The first deploy often takes a minute. **Settings → Pages** shows the live URL.

### Point canonical links at that URL

`index.html`, the three files in `blog/`, `sitemap.xml`, and `robots.txt` contain the placeholder:

`https://USERNAME.github.io/anish-portfolio-website`

Replace `USERNAME` with your GitHub username, commit, and push. Relative links (CSS, resume, blog posts) already work without that change. The placeholder only affects SEO and link-preview tags.

`.nojekyll` is in the repo so GitHub Pages serves the files as-is and does not run Jekyll.

## Attach your own domain later

Nothing here is tied to a registrar. When you buy a domain, follow [GitHub’s custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site). Short version:

1. In the repo: **Settings → Pages → Custom domain**. Enter the domain (`www.example.com` or `example.com`). GitHub commits a `CNAME` file with that single line. That file is what connects this repository to the domain. Do not copy anyone else’s `CNAME`.
2. At the registrar, add DNS and wait for it to propagate:
   - **Apex** (`example.com`): four A records to GitHub Pages — `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - **www**: one CNAME to `<your-github-username>.github.io`. Point it at the user site host, not at `/anish-portfolio-website`.
3. After DNS checks out, turn on **Enforce HTTPS** in Pages. Use one host (apex or `www`) in the `CNAME` file; send the other to it with a redirect at the registrar if you want both.
4. Replace `https://USERNAME.github.io/anish-portfolio-website` in this repo with `https://your-domain` (keep paths such as `/blog/...`), then push.

Confirm the four A-record addresses in GitHub’s docs on the day you buy the domain. They are stable, and the docs are the source of truth.

## What’s on the site

- Homepage: summary, skills, six roles, education, AWS Cloud Practitioner, contact, blog cards
- Resume PDF: `assets/anish-gurung-resume.pdf`
- Posts: event-driven NAV processing, Oracle/PL/SQL tuning, Spring Boot delivery on Kubernetes

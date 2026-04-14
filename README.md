# MMG Proposal — drvizuals × Alberto

Live proposal site for Majors Management Group.
Static, single-file, zero dependencies. Deploys via GitHub + Vercel CLI.

---

## Deploy — Full Terminal Flow

### Prerequisites (one-time)

```bash
# Install tools if you don't have them
brew install git gh node          # macOS — Homebrew
npm i -g vercel                   # Vercel CLI

# Auth both
gh auth login                     # GitHub
vercel login                      # Vercel
```

### 1 · Initialize git locally

```bash
cd mmg-proposal
git init
git add .
git commit -m "Initial proposal for MMG"
git branch -M main
```

### 2 · Create the GitHub repo and push

One command if you have `gh` CLI installed:

```bash
gh repo create mmg-proposal --private --source=. --remote=origin --push
```

Or do it manually on github.com, then:

```bash
git remote add origin https://github.com/YOUR-USERNAME/mmg-proposal.git
git push -u origin main
```

Use `--private` so the proposal isn't publicly browseable. Vercel can still read it once linked.

### 3 · Deploy to Vercel

```bash
vercel link                  # links this folder to a new Vercel project
vercel --prod                # ships production
```

The CLI will ask:
- **Set up and deploy?** → yes
- **Scope?** → your personal account or team
- **Link to existing project?** → no
- **Project name?** → `mmg-proposal` (or whatever)
- **Directory?** → `./` (just hit enter)
- **Override settings?** → no

You'll get a production URL like `mmg-proposal.vercel.app`. Send that to Marcus.

### 4 · Link GitHub for auto-deploys (recommended)

In the Vercel dashboard → your project → **Settings → Git → Connect Git Repository** → pick the GitHub repo.

Now every `git push` to main auto-deploys. Every push to a branch gets a preview URL.

---

## Iterating on the proposal

```bash
# Edit index.html in your editor

# Preview locally:
python3 -m http.server 8000       # then open localhost:8000
# or:
npx serve .

# Ship changes
git add .
git commit -m "Updated pricing / copy / whatever"
git push                          # auto-deploys if step 4 done
# or if you skipped step 4:
vercel --prod
```

---

## Custom domain (looks more legit)

In the Vercel dashboard → **Settings → Domains → Add**

Point a subdomain you own, e.g. `mmg.drvizuals.com`:
1. Add it in Vercel
2. Vercel shows a CNAME record
3. Add the CNAME in your DNS provider (Cloudflare, Namecheap, etc.)
4. Propagates in a few minutes

Now send Marcus `mmg.drvizuals.com` instead of a `.vercel.app` URL.

---

## Project structure

```
mmg-proposal/
  index.html       ← the entire proposal (single file, 45KB)
  vercel.json      ← security headers + clean URLs
  .gitignore
  README.md        ← this file
```

No build step. No framework. No node_modules. It's deliberately simple so it can live on Vercel's edge for free and load instantly.

---

## WhatsApp links

Every pricing button and contact link uses:
```
https://wa.me/[number]?text=[urlencoded-message]
```

Numbers already wired in `index.html`:
- Dani — +1 438 630 7806
- Alberto — +1 786 390 0074

To change the pre-filled messages, search `wa.me` in `index.html` and edit the `?text=` parameter.

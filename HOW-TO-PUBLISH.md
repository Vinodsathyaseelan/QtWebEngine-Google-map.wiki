# How to publish this wiki

## Option A: Edit on GitHub (simple)
1) In your repo, go to **Settings ▸ General ▸ Features** and **enable Wiki**.  
2) Click the new **Wiki** tab → **Create the first page**.  
3) Copy the content from these files into matching pages (e.g., `Home`, `Getting Started`, etc.).

## Option B: Push via git (recommended)
```bash
# replace OWNER/REPO
git clone https://github.com/<OWNER>/<REPO>.wiki.git
cd REPO.wiki

# copy all files from this starter into the wiki repo
cp -R /path/to/github-wiki-starter/* .

git add .
git commit -m "Add wiki starter"
git push origin main  # or 'master' depending on default
```

## Tips
- Use `_Sidebar.md` to control the wiki's left nav.
- Use `_Footer.md` for a small signature or legal note.
- Store images under `images/` and reference with relative paths.

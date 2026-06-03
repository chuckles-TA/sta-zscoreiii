# Git setup — sta-zscoreiii
# Run these on i7-860DebBW from your preferred parent directory (e.g. ~/projects/)

# 1. Copy the repo scaffold to your machine (or recreate it — files are short)
#    Assumed local path: ~/projects/sta-zscoreiii/

cd ~/projects/sta-zscoreiii

# 2. Initialise git
git init
git branch -M main

# 3. Stage everything
git add .

# 4. First commit
git commit -m "v001: initial scaffold — 3x price Z + 3x volume Z, sigma bands, bg tint"

# 5. Create the remote repo on GitHub
#    Option A — GitHub CLI (recommended if installed):
gh repo create chuckles-TA/sta-zscoreiii --public --source=. --remote=origin --push

#    Option B — manual (if gh not installed):
#    a. Go to https://github.com/new
#    b. Name: sta-zscoreiii  |  Owner: chuckles-TA  |  Public  |  No README (we have one)
#    c. Then:
git remote add origin https://github.com/chuckles-TA/sta-zscoreiii.git
git push -u origin main

# ─── Future version workflow ───────────────────────────────────────────────────
# Copy previous pine file, rename to next version, edit, then:
#   git add pine/ZScoreIII_v002.pine docs/CHANGELOG.md
#   git commit -m "v002: <brief description>"
#   git push

Interrupt is control-C (^C).
~/medstudy-ai $ pkg update && pkg upgrade -y
Hit:1 https://termux.net stable InRelease
All packages are up to date.
Hit:1 https://termux.net stable InRelease
All packages are up to date.
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
~/medstudy-ai $ pkg install git unzip -y
git is already the newest version (2.54.0).
unzip is already the newest version (6.0-10).
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
~/medstudy-ai $ termux-setup-storage

It appears that directory '~/storage' already exists.
This script is going to rebuild its structure from
scratch, wiping all dangling files. The actual storage
content IS NOT going to be deleted.

Do you want to continue? (y/n) y
~/medstudy-ai $ cd ~/storage/downloads
~/storage/downloads $ unzip -o MEDSTUDY_AI_source.zip -d ~/
Archive:  MEDSTUDY_AI_source.zip
  inflating: /data/data/com.termux/files/home/medstudy-ai/lib/supabase.js
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/globals.css
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/page.js
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/layout.js
  inflating: /data/data/com.termux/files/home/medstudy-ai/app/api/study/route.js
  inflating: /data/data/com.termux/files/home/medstudy-ai/.env.example
  inflating: /data/data/com.termux/files/home/medstudy-ai/README.md
  inflating: /data/data/com.termux/files/home/medstudy-ai/package.json
  inflating: /data/data/com.termux/files/home/medstudy-ai/supabase/schema.sql
  inflating: /data/data/com.termux/files/home/medstudy-ai/next.config.mjs
~/storage/downloads $ cd ~/medstudy-ai
~/medstudy-ai $ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: will change to "main" in Git 3.0. To configure the initial branch name
hint: to use in all of your new repositories, which will suppress this warning,
hint: call:
hint:
hint:   git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint:   git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /data/data/com.termux/files/home/medstudy-ai/.git/
~/medstudy-ai $ git add .
~/medstudy-ai $ git -c user.name="MEDSTUDY User" -c user.email="your-email@example.com" commit -m "Upload MEDSTUDY AI source"
[master (root-commit) 2aad334] Upload MEDSTUDY AI source
 10 files changed, 167 insertions(+)
 create mode 100644 .env.example
 create mode 100644 README.md
 create mode 100644 app/api/study/route.js
 create mode 100644 app/globals.css
 create mode 100644 app/layout.js
 create mode 100644 app/page.js
 create mode 100644 lib/supabase.js
 create mode 100644 next.config.mjs
 create mode 100644 package.json
 create mode 100644 supabase/schema.sql
~/medstudy-ai $ git branch -M main
~/medstudy-ai $ git remote add origin https://github.com/duc2708-hehe/MEDSTUDY-AI.git
~/medstudy-ai $ git push -u origin main
Username for 'https://github.com':

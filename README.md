# website

Website files synced from the Hostinger server (`u851088512@145.79.210.146`).

## How to pull the site files from the server

The GitHub Actions workflow [`pull-from-hostinger.yml`](.github/workflows/pull-from-hostinger.yml)
connects to the server over SSH, downloads the site files with rsync, and commits
them into the `site/` folder of this repo.

### One-time setup

1. Open this repo on GitHub → **Settings** → **Secrets and variables** → **Actions**.
2. Click **New repository secret**.
3. Name: `SSH_PASSWORD` — Value: the SSH password for `u851088512`.

### Run it

1. Go to the **Actions** tab → **Pull site files from Hostinger** → **Run workflow**.
2. `remote_path` defaults to `public_html` (the main domain's web root on Hostinger).
   For an addon domain, use `domains/<your-domain>/public_html` instead — the
   workflow's first step prints the server's directory layout in the run log if
   you're not sure.
3. When the run finishes, the files appear in the `site/` folder on this branch.

> **Security note:** the password lives only in the GitHub secret — never commit
> it to this repo. If the password has been shared anywhere (chat, email), change
> it in Hostinger hPanel and update the secret.

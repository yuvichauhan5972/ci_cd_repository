# Simple HTML CI/CD Project

A beginner-friendly static website deployed to an Ubuntu EC2 instance using GitHub Actions and Nginx.

## Project files

- `index.html` — website structure
- `style.css` — page styling
- `script.js` — button interaction
- `.github/workflows/deploy.yml` — automatic deployment workflow

## 1. Upload the project to GitHub

Create an empty GitHub repository, extract this ZIP, then run these commands inside the project folder:

```bash
git init
git add .
git commit -m "Add simple HTML CI/CD project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

If `origin` already exists, update it instead:

```bash
git remote set-url origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

## 2. Add GitHub repository secrets

Open your repository → **Settings → Secrets and variables → Actions → New repository secret**.

Create these three secrets:

| Secret name | Value |
|---|---|
| `EC2_HOST` | Your EC2 public IPv4 address or public DNS |
| `EC2_USER` | Usually `ubuntu` for Ubuntu EC2 |
| `EC2_SSH_KEY` | Entire private PEM key, including BEGIN and END lines |

Do not upload your PEM key to the repository. Paste the original multiline private key into the secret; do not base64-encode it.

## 3. Configure EC2

- Use an Ubuntu EC2 instance.
- Its security group must allow inbound SSH (TCP 22) from GitHub-hosted runner IP ranges or, for a learning setup, temporarily from your network as appropriate.
- Allow HTTP (TCP 80) from `0.0.0.0/0`.
- The EC2 user's SSH public key must match the private key saved in `EC2_SSH_KEY`.
- The Ubuntu user must be able to run `sudo` without an interactive password (the default for standard Ubuntu EC2 images).

## 4. Run the pipeline

Push a change to the `main` branch. Open GitHub → repository → **Actions** to see the workflow.

You can also start it manually using **Run workflow**.

When it succeeds, open:

```text
http://YOUR_EC2_PUBLIC_IP
```

## 5. Test automatic deployment

Edit the heading in `index.html`, then run:

```bash
git add .
git commit -m "Update website heading"
git push
```

The push triggers the workflow and deploys the updated site.

## Troubleshooting

- **Workflow does not appear:** confirm the file is exactly `.github/workflows/deploy.yml` and has been pushed to GitHub.
- **Authentication failed:** check `EC2_USER`, `EC2_HOST`, and that `EC2_SSH_KEY` contains the complete matching private key.
- **Connection timed out:** check the EC2 public IP and inbound SSH rule.
- **Website not reachable:** check inbound HTTP port 80 and run `sudo systemctl status nginx` on EC2.
- **Permission denied:** confirm the EC2 user can use `sudo` non-interactively.

This workflow installs Nginx, copies the website to `/var/www/simple-html-cicd`, configures the default Nginx site, validates the configuration, and reloads Nginx.

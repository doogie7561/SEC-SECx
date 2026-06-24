# Security+ & SecurityX Trainer

A mobile-friendly, single-page HTML training app for Security+ and SecurityX practice.

## What is included

- `index.html` — the full app. No build step required.
- `.gitlab-ci.yml` — GitLab Pages deployment pipeline.
- `.gitignore` — basic ignores for local files.

## How to use locally

Open `index.html` in a browser.

Your progress is saved in the browser's local storage on that device. Use the app's export/import option to move progress between devices.

## How to deploy with GitLab Pages

1. Create a new GitLab project.
2. Upload these files to the root of the repository:
   - `index.html`
   - `.gitlab-ci.yml`
   - `.gitignore`
   - `README.md`
3. Commit to your default branch, usually `main`.
4. Go to **Build → Pipelines** and wait for the `pages` job to finish.
5. Go to **Deploy → Pages** to find your public GitLab Pages URL.

## Updating the app

Replace `index.html`, commit the change, and GitLab Pages will redeploy automatically.

## Notes

This app uses original practice questions and study content. It does not include real CompTIA exam questions or brain dumps.

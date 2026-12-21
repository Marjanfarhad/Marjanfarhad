# Portfolio Control Guide

This repository is the control centre for the public professional portfolio:

- Public website: https://marjanfarhad.github.io/Marjanfarhad/
- Repository: https://github.com/Marjanfarhad/Marjanfarhad
- Main website file: `portfolio/index.html`
- Deployment workflow: `.github/workflows/deploy-portfolio.yml`

## 1. Important: this is a static website, not an admin dashboard

GitHub Pages serves a static website. There is no separate website username/password, CMS, or public admin panel. Website content is changed in this GitHub repository by an account with repository write access. Do not place GitHub tokens, passwords, private records, or confidential documents in the website files.

## 2. What to edit

| Change | File / location |
| --- | --- |
| Name, headline, profile, experience, education, languages, expertise and consultancy text | `portfolio/index.html` |
| Page colours, spacing, layout and mobile styles | CSS inside the `<style>` block in `portfolio/index.html` |
| Navigation labels and section order | Navigation and section markup in `portfolio/index.html` |
| GitHub profile introduction and portfolio link | `README.md` |
| Publishing configuration | `.github/workflows/deploy-portfolio.yml` |

Do not edit the deployment workflow unless a technical change is required.

## 3. Safe editing from an Android phone

1. Sign in to GitHub using your own account.
2. Open the repository: https://github.com/Marjanfarhad/Marjanfarhad
3. Open `portfolio/index.html`.
4. Tap the pencil / Edit control. If GitHub opens a simplified view, use the browser menu and select Desktop site.
5. Make a small, specific change. Avoid replacing the entire HTML file for a minor text correction.
6. Review the diff before saving. Confirm that only the intended lines changed.
7. Commit directly to `main` only after review. The commit is a public change and can trigger a website deployment.

For larger changes, use a separate branch and review the result before merging to `main`. Do not add a new repository for routine portfolio updates.

## 4. Automatic publishing and verification

The existing workflow watches changes under `portfolio/**` and changes to its own workflow file. A commit to `portfolio/**` on `main` triggers:

1. A basic check that `portfolio/index.html` exists and contains required page markers.
2. GitHub Pages configuration and site artifact upload.
3. Deployment to GitHub Pages.

Check the result here: https://github.com/Marjanfarhad/Marjanfarhad/actions

A successful run should show both **build** and **deploy** jobs as completed successfully. Then open the public website in a private/incognito browser tab and check the changed section on both mobile and desktop widths. A successful workflow confirms deployment, not full visual, accessibility, or factual review.

## 5. Rollback if a published change is wrong

1. Open the repository's commit history: https://github.com/Marjanfarhad/Marjanfarhad/commits/main/
2. Identify the exact commit that introduced the problem.
3. Use GitHub's **Revert** option for that commit, or restore the previous file version after comparing it carefully.
4. Confirm the rollback commit and wait for a successful Pages workflow.
5. Reopen the public site and verify the correction.

Do not delete the repository, disable Pages, or overwrite unrelated files as a rollback method.

## 6. Content and privacy rules

Before publishing any change:

- Verify names, titles, dates, responsibilities, qualifications and claims against the user's confirmed information.
- Keep completed qualifications separate from education that is still in progress.
- Distinguish documented employment and achievements from proposed consultancy services.
- Do not claim programme outcomes, behaviour change, reach, impact, institutional endorsement or certifications without evidence.
- Do not publish identity documents, certificates, employment verification documents, confidential university information, private health information, passwords, access tokens, or confidential programme data.
- Do not add a personal phone number or email address without explicit approval.
- Keep the independence notice and the distinction between RCCE and SBC accurate.

## 7. Current operating boundaries

- Keep using this existing repository: `Marjanfarhad/Marjanfarhad`.
- Do not create a replacement repository for the portfolio.
- Do not change the separate Medical AI Studio repository as part of portfolio maintenance.
- Public commits and deployments must be intentional and reviewed.
- A static-site admin dashboard would require a separate authenticated content-management architecture. It is not present in the current GitHub Pages setup and should not be simulated by exposing credentials or adding an insecure login form.

## 8. Quick links

- [Public portfolio](https://marjanfarhad.github.io/Marjanfarhad/)
- [Repository](https://github.com/Marjanfarhad/Marjanfarhad)
- [Portfolio source file](https://github.com/Marjanfarhad/Marjanfarhad/blob/main/portfolio/index.html)
- [GitHub Pages settings](https://github.com/Marjanfarhad/Marjanfarhad/settings/pages)
- [Deployment history](https://github.com/Marjanfarhad/Marjanfarhad/actions)
- [Commit history](https://github.com/Marjanfarhad/Marjanfarhad/commits/main/)

# ID-a-thon tier quiz

A four-question quiz that suggests a tier for the iNaturalist ID-a-thon (January 1–31, 2027): Getting started, Building skills, Leveling up, or Going deep.

The whole quiz is one self-contained file, `index.html`. It has no build step, no dependencies, and no server code.

## What it touches

- **Reads** a count of each person's IDs for others from iNaturalist's public API (`api.inaturalist.org/v1/identifications`, `per_page=0`). Only GET requests are made, with no sign-in or cookies. A visit makes at most 5 lookups.
- **Loads** the cut-out images from `static.inaturalist.org`.
- **Links** to pages on www.inaturalist.org.

It doesn't write to iNaturalist, change the wiki, use a custom domain, or run GitHub Actions. The page's Content-Security-Policy only allows connections to the API and images from static.inaturalist.org. Usernames aren't stored anywhere.

## Hosting on GitHub Pages

1. Create a new **public** repository under your personal account named `id-a-thon-quiz` (not under the iNaturalist organization).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the root of the `main` branch.
3. Go to **Settings → Pages**. Under "Build and deployment," choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two, the quiz is live at `https://<your-username>.github.io/id-a-thon-quiz/`.

Leave the **Custom domain** field empty.

Bookmark links build themselves from the page's own address, so nothing needs editing after you move or rename the repo.

## Making changes

Edit the source prototype (the `CONTENT` block at the top), rebuild it with `build_deploy.py`, and replace `index.html` here. The prototype and the build script stay out of this repo, because the prototype carries internal review notes. Every change to `main` goes live within a few minutes.

To take the quiz down, turn off GitHub Pages in Settings → Pages, or delete the repository.

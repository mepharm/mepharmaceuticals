# How to go back to the previous website

Any one of these is enough. None of them deletes the new site, so you can switch forward again later.

## 1. Fastest: Netlify, no files to edit

1. Sign in to Netlify and open the meprx.com site.
2. Open **Deploys** and pick the last deploy from before the new site went live.
3. Choose **Publish deploy**.

This stays in place until the next change to the live branch, so do option 2 as well if you want it to last.

## 2. Lasting: change one word on GitHub

1. Open `netlify.toml` in this repository and choose the pencil (Edit).
2. Change `publish = "sites/new"` to `publish = "sites/previous"`.
3. Commit to `master`. Netlify republishes the previous site.

To return to the new site, change the word back.

## 3. Undo everything: GitHub's Revert button

Open the merged pull request for the new website, choose **Revert**, and merge the pull request that creates.
This puts the repository back as it was. The old site is then rebuilt from its source files with 2020 software, so options 1 and 2 are safer.

## What is where

- `sites/new/` is the new website.
- `sites/previous/` is a ready-made copy of the website as of commit `fc1e861` (April 18, 2023).
- `content/`, `config/`, `static/`, `themes/` and the rest are the previous website's source files, unchanged.

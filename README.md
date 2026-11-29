# Transport Visualization

Animation renders by Shafiul Islam, hosted on YouTube and shown on one page:
https://shafiarch.github.io/works_transport_visualization/

**Manage the videos:** https://shafiarch.github.io/works_transport_visualization/manage.html
(not linked from the page, so visitors do not see it; bookmark it)

## Publish

Settings, Pages, Build and deployment: Deploy from a branch, `main`, folder `/ (root)`.
No build step.

## Adding renders: the Transport Works Manager

Open the manager from the link at the top of this file. No token and no sign in: the manager
only reads the list from GitHub and makes a zip for you to upload.

1. Paste one or more YouTube links and press Add (youtu.be, watch, shorts and embed links all
   work; the title is filled in from YouTube). Links kept in `.txt` files in the repository are
   offered too: "Add them".
2. Add tags (Bridge, Rain, Night ...); they become the filter buttons on the page. Order the
   list by dragging or with the arrows; new renders go to the top. The starred render is shown
   large at the top of the page.
3. Preview shows the page with your changes before anyone else sees them.
4. Download update (zip). Unzip it, open the upload page on GitHub (the manager has the button:
   Add file, Upload files), drag the `content` folder onto it and press Commit changes. The page
   updates about a minute later.

On a phone, use "Copy the list" in the same dialog and paste it over everything in
`content/videos.json` with GitHub's editor (the pencil).

The draft stays in that browser until GitHub has it; when the manager sees the update on
GitHub it says so and clears the draft. "Open a saved update" continues from a downloaded zip
on another computer. The manager is one self-contained file: saved on a computer and opened
from there, it works the same.

## What is where

| What | Where |
| --- | --- |
| The list of videos, their order, titles and tags | `content/videos.json` |
| The page | `index.html`, `assets/site.css`, `assets/site.js` |
| The manager | `manage.html` (everything inside the one file) |

The page loads only the YouTube thumbnails; the player (youtube-nocookie.com) is made when a
video is opened, so 30 or more renders stay light. Each video has its own link, `#v=` and its
YouTube id; `?draft` shows the manager's unpublished draft. Themes Trace, Night and Clay are
shared with the other ShafiArch sites.

## Rules

- No em dashes or en dashes in text, code comments or docs.
- Commits are authored and committed as Shafiul Islam
  (`145989139+ShafiArch@users.noreply.github.com`), with no co-author lines.
- Whenever `assets/site.css` or `assets/site.js` changes, raise `?v=N` on its tag in `index.html`.

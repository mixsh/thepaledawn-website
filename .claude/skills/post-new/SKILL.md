---
name: post-new
description: Create a new, empty devlog post for The Pale Dawn website, dated today. Use when the user wants to start/create a new post. Creates the YYYY-MM-DD/ directory with an index.html following the same structure as the existing posts.
---

# Create a new devlog post

1. Get today's date: `date +%F` (local time, `YYYY-MM-DD`). Use it as `<date>`. Also get the display date: `date '+%d / %m / %Y'` (`DD / MM / YYYY`, e.g. `05 / 12 / 2026`). Use it as `<display-date>`.
2. If `<date>/` already exists in the repo root, stop and tell the user. Don't overwrite anything.
3. Create the directory and the page from the template next to this file:

   ```sh
   mkdir <date> && sed -e "s|{{DISPLAY_DATE}}|<display-date>|g" -e "s|{{DATE}}|<date>|g" .claude/skills/post-new/template.html > <date>/index.html
   ```

   The template is a copy of the standard post page: the same head (description, title, favicon, RSS link, `../` stylesheets and components), `site-header`, an `<h2><time>` with the ISO date in `datetime` and the display date as its text, and a `<section class="post">`. It has empty paragraphs and a placeholder `<figure>` with a `<video>` for the user to fill in. If the existing posts' structure has changed since the template was written (compare with the newest `YYYY-MM-DD/index.html`), update the template to match first.
4. If the user gave content (text, video file names), put it in the post. Otherwise leave the placeholders.
5. Don't add the post to `index.html` or `feed.xml`. That's done by `/post-prepare-publish` once the post is written. Tell the user the path of the new file and remind them of that.

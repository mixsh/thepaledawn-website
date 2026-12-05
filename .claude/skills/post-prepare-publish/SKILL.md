---
name: post-prepare-publish
description: Publish a new devlog post on The Pale Dawn website. Use when the user says they created a new post (a new YYYY-MM-DD/ directory with an index.html and media). Proofreads the post's English, adds it to the root index.html list, and adds an item with a summary to feed.xml.
---

# New devlog post

The user has created a new post directory named after its date (e.g. `2026-12-05/`), containing `index.html` plus media (webm videos, images). Do the steps below. If the user didn't name the directory, find it: the newest `YYYY-MM-DD/` directory, or the one that is untracked / not yet listed in the root `index.html`.

## 1. Review and fix English

- Read `<date>/index.html` in full.
- Fix spelling, grammar, punctuation, typos, agreement, articles and clearly awkward phrasing **in the text content only**.
- Preserve the author's voice, tone and meaning. Do not rewrite sentences that are already correct, restructure paragraphs, or add/remove content.
- Do not touch markup, attributes, file names, or code/identifiers (e.g. Lua snippets, system names).
- Game-specific terms (hominid, Pleistocene, Drive, Task, etc.) are intentional.
- Check the `<head>` matches the other posts: `<title><date> | The Pale Dawn</title>`, the meta description, and the RSS link
  `<link rel="alternate" type="application/rss+xml" title="The Pale Dawn" href="/feed.xml" />` after the favicon link. Add it if missing.
- Verify media referenced by the page exists in the directory.

## 2. Add the post to the root `index.html`

Add a list item at the **top** of the `<ul>` (newest first), matching the existing format exactly:

```html
                <li><a href="./<date>/"><date></a></li>
```

Skip if it's already there.

## 3. Add the post to `feed.xml`

Insert a new `<item>` as the **first** item in the channel (right after the `<atom:link .../>` line), matching the existing format:

```xml
    <item>
      <title><date></title>
      <link>https://thepaledawn.m1cz.com/<date>/</link>
      <guid isPermaLink="true">https://thepaledawn.m1cz.com/<date>/</guid>
      <pubDate><Day>, <DD> <Mon> <YYYY> 00:00:00 GMT</pubDate>
      <description>SUMMARY</description>
    </item>
```

- `pubDate` is RFC 822 with the correct weekday (compute it, e.g. `date -u -d <date> '+%a, %d %b %Y 00:00:00 GMT'`).
- The summary: one or two sentences, in the style of the existing ones — the post's main topic first, then "Also: ..." for minor items if any. Plain text; escape `&`, `<`, `>`.
- Skip if an item for this date already exists (update its summary only if asked).
- Validate the XML afterwards: `xmllint --noout feed.xml` (or `python -c "import xml.dom.minidom,sys;xml.dom.minidom.parse('feed.xml')"`).

## 4. Report

Tell the user briefly: the English fixes made (a short list of before → after for each, so they can veto any), and the feed summary you wrote. Do not commit unless asked.

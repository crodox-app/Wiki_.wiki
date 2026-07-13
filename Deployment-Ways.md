# Deployment Ways

This page defines the deployment ways for this workspace and should be used as the reference for all contributors.

---

## Overview

There are two repositories involved:

1. **Wiki content repository**
   - Remote: `https://github.com/crodox-app/Wiki.wiki.git`
   - Purpose: All wiki pages (`Home`, `Syntax-Overview`, `_Sidebar`, etc.)

2. **Code repository README bridge**
   - Remote: `https://github.com/crodox-app/Wiki`
   - Purpose: Code tab `README.md` that links into the wiki pages

---

## Deployment Way 1 - Deploy wiki content (primary)

Use this way for page edits, new docs, navigation updates, and image references.

Workflow:

1. Edit files in the local wiki clone (`03_Wiki`)
2. Validate links and page navigation
3. Commit and push to `main` of `Wiki.wiki.git`

Result:

- Changes are visible in the GitHub **Wiki** tab (`/wiki/...` routes)

Link rule for wiki pages:

- Internal links must route to wiki pages (not local `.md` files)
- Preferred format:
  - `https://github.com/crodox-app/Wiki/wiki/Page-Name`

---

## Deployment Way 2 - Deploy Code tab README bridge

Use this way when the Code tab `README.md` needs updates.

Workflow:

1. Edit `README.md` in repository `crodox-app/Wiki`
2. Ensure links point to `/wiki/Page-Name`
3. Commit and push to `main`

Result:

- Users on the **Code** tab can click through to the wiki without 404 errors

---

## Deployment Way 3 - Emergency rollback

If a bad update was pushed:

1. Identify the last good commit
2. Revert commit on the affected repository (`Wiki.wiki.git` or `Wiki`)
3. Push revert to `main`
4. Verify page loading in browser

---

## Required checks before every push

1. Confirm target repository and remote URL
2. Confirm branch is `main`
3. Confirm internal wiki links route to `/wiki/...`
4. Confirm no unintended files are staged
5. Confirm key pages load (`Home`, `Syntax-Overview`, `Template-Editor`)

---

## Ownership note

This document is the deployment reference for everyone using this workspace, including future assistant sessions.
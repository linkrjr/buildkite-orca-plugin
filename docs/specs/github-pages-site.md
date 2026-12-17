# Plugin website on GitHub Pages

Type: FEATURE
Tech stack: Static HTML + CSS (no build step, one small inline script), published to GitHub Pages by a GitHub Actions workflow

## Problem
The Buildkite plugin for Orca has no public page: someone who finds it has to read a developer-oriented README to learn what it does, how to install it and whether it is safe to give it a Buildkite token. A single, self-contained landing page lets Orca users understand, trust and install the plugin in a minute.

## User stories
- As an Orca user, I can see what the plugin does at a glance so that I can decide whether it's worth installing.
- As an Orca user, I can copy the install command and know which token scopes to create so that I can set it up without reading the source.
- As a security-minded user, I can read where my Buildkite token is stored and where it is sent so that I can trust the plugin with it.
- As the maintainer, I can push to main and have the page republish with the current plugin version so that it never shows a stale version.

## Acceptance criteria
- AC1: After a push to main, a GitHub Actions workflow publishes the site to the repository's GitHub Pages URL, and the page loads there.
- AC2: The workflow publishes only the site's own files; no plugin source, tests, specs or emoji assets are reachable on the published site.
- AC3: The page shows the plugin version from the plugin manifest on main at deploy time (today "1.0.2"); after the manifest version changes and main is pushed, the published page shows the new version without the page being edited.
- AC4: The page is a single page containing, in order: hero, panel mock, features, install, token setup, security and privacy, credits and license, footer.
- AC5: The hero shows the title "Buildkite for Orca", a one-sentence description ("Buildkite builds for the active workspace, in a sidebar panel."), the version, a primary link to the Install section and a link to the GitHub repository.
- AC6: The features section describes these five capabilities: sign in with a Buildkite API token; automatic pipeline match from the workspace's git remote with a manual picker as fallback; a list of up to 20 builds with jobs, branch filter and pipeline filter; auto-refresh every 15 seconds with rate-limit and offline handling; Rebuild and Cancel from the panel, with blocked builds linking to Buildkite to unblock them.
- AC7: The install section shows the command `orca plugin install linkrjr/buildkite-orca-plugin` as selectable text and states that Orca asks the user to approve the plugin's access (its own storage, its own secrets, reading the active workspace) before installing.
- AC8: With JavaScript enabled, a Copy button next to the install command copies the exact command to the clipboard and shows "Copied" for about 2 seconds, then returns to "Copy".
- AC9: If copying to the clipboard fails or is unavailable, the button label shows "Press Ctrl/Cmd+C" and the install command text is selected.
- AC10: With JavaScript disabled, the Copy button is not shown and every section's content is still visible and readable.
- AC11: The token setup section lists the read scopes the token needs (user, organizations, pipelines, builds), says that adding write builds enables Rebuild and Cancel, and that without it those buttons are hidden; it links to Buildkite's API access token page.
- AC12: The security and privacy section states that the token is kept in Orca's secret storage, is sent only to `https://api.buildkite.com`, never appears in the panel, and is deleted on Sign out or when Buildkite rejects it.
- AC13: The panel mock is static HTML/CSS (not an image) showing a Buildkite panel with at least four fake builds in the states running, passed, failed and blocked, each with build number, branch, commit message, author and duration; it has no working controls and no data from any real Buildkite account.
- AC14: The panel mock has a text alternative for screen readers describing it as an illustration of the panel.
- AC15: The credits section credits buildkite/emojis as the source of the job emoji images (with a link) and states the plugin's MIT license with a link to the LICENSE file.
- AC16: The footer links to the GitHub repository and to the README for development details; the page has no development section of its own.
- AC17: The page follows the visitor's OS light/dark preference, has no theme toggle, and body text and the panel mock's state colours are readable in both themes (text contrast at least 4.5:1).
- AC18: At a viewport 360px wide, no section scrolls horizontally except the install command block, and all text is readable without zooming.
- AC19: Loading the page makes no network requests outside the site's own origin: no web fonts, analytics, trackers or CDN scripts.
- AC20: If the version cannot be read from the manifest at deploy time, the workflow fails and the previously published page stays live.
- AC21: The README gains one line near the top linking to the published site; the rest of the README is unchanged.
- AC22: The page never says that block steps can be unblocked inside the panel.
- AC23: No file of the plugin itself (manifest, source, tests, assets, scripts) changes, and `orca plugin validate .` still passes.

## Detailed behaviour
**Hero.** Plugin name, one-sentence description, version badge (e.g. "v1.0.2"), "Install" button scrolling to the install section, "View on GitHub" link.

**Panel mock.** Beside or below the hero (below on narrow screens). Looks like the Orca right-sidebar panel: a header with "Buildkite" and the matched pipeline name, a "This branch only" toggle drawn in its off state, and four or more build rows. Each row: state badge (running, passed, failed, blocked), build number, pipeline, branch, first line of a made-up commit message, author name, relative start time, duration. One row may be drawn expanded showing two or three jobs. Nothing in the mock reacts to clicks or hovers beyond normal text selection.

**Features.** Five short items (title + one or two sentences each), as listed in the features criterion, written for users, not developers.

**Install.** The command in a code block with the Copy button (JS only). On click: copies, label changes to "Copied", reverts after about 2 seconds. If the clipboard is unavailable or copying fails, the label shows "Press Ctrl/Cmd+C" and the command text is selected instead. A sentence below explains the approval prompt and the three access requests. A sentence says to open the Buildkite panel from Orca's right sidebar afterwards.

**Token setup.** Numbered steps: create an API access token in Buildkite, pick the scopes (read user, organizations, pipelines, builds; optional write builds for Rebuild and Cancel), paste it into the panel's sign-in field. Notes that the plugin checks the token before saving it and that "Replace token" validates the new one before overwriting.

**Security and privacy.** Plain statements from the security criterion, plus that the page itself collects nothing.

**Credits and license.** As in the credits criterion, plus that each logo belongs to its creator.

**Footer.** Repository link, README link, license name.

States: the page is static, so there is no loading, empty or error state beyond the Copy button's failure fallback. If the version cannot be read at deploy time, the workflow fails rather than publishing a page with a missing or placeholder version.

## Access and permissions
The page is public and read-only. Only the repository's pushes to main trigger a publish; the workflow needs only the permissions GitHub Pages deployment requires.

## Business rules
- The install command is exactly `orca plugin install linkrjr/buildkite-orca-plugin`.
- The version shown always comes from the plugin manifest at deploy time; it is never typed into the page by hand.
- No third-party requests; system font stack only.
- The page must not claim features the plugin lacks: block steps are unblocked in Buildkite, not in the panel.
- Minimum supported width 360px.

## Scope
- In scope: one landing page with its stylesheet and the inline copy script, kept in its own folder; the GitHub Actions publish workflow with version injection; one README line linking to the site.
- Out of scope: extra docs pages, a developer/architecture section, real screenshots, a custom domain, analytics, a theme toggle, an interactive or data-driven panel demo, localisation, enabling Pages in the repo settings (the maintainer does that once).
- Must stay unchanged: all plugin code, the plugin manifest, tests, emoji assets and scripts, the existing spec, and the README apart from the added link line.

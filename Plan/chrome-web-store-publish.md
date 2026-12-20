# Chrome Web Store Publishing: 5-Day Plan

Status: Planned
Started: 2026-12-20
Last updated: 2026-12-20

Publish Screen Snap as a public Chrome extension. The app code is already Manifest V3, self-contained, and free of remote code, so most of the work is packaging, store assets, and the privacy form.

## Time and cost

- **Prep work:** 5 working days. Days 1, 4 and 5 are focused half days; Days 2 and 3 carry the screenshot and copy work.
- **Review:** typically 1 to 3 business days, sometimes longer. Allow up to 2 weeks for a first submission and plan for one rejection cycle. The review wait is outside the 5 working days.
- **Fee:** one-time developer registration fee (historically US$5; confirm the current amount at signup).
- **Updates:** every new version goes through review again.

## What you need before starting

- [ ] A Google account with 2-step verification enabled.
- [ ] A payment method for the one-time registration fee.
- [ ] A public support URL (GitHub issues works) and a homepage URL (the GitHub repo).
- [ ] A publicly reachable privacy policy URL.
- [ ] A decision on the store name and category (see below).

## Decisions to confirm before Day 1

- [ ] **Store name:** use **Screen Snap**. The manifest still says "Screen Snap & Rectangle Editor", which no longer matches the tool set or the README. The store name comes from `manifest.json`, so update it there.
- [ ] **Manifest description (max 132 characters):** suggested text, 114 characters:
  `Capture viewport, area, full page, or window screenshots. Annotate with shapes, text, and blur, then copy or save.`
- [ ] **Category:** Productivity (recommended) or Developer Tools.
- [ ] **Version:** keep `1.1.0` for the first store upload, or bump to `1.2.0` if you want the store release to stand apart from the current build. If the minor version changes, update the `v1.1` badge in `popup/popup.html` to match.
- [ ] **License:** add an MIT `LICENSE` file to match the README claim.
- [ ] **Privacy policy hosting:** GitHub Pages, or the public GitHub URL of `PRIVACY.md`. GitHub Pages is cleaner.
- [ ] **Visibility:** Public. Use Unlisted if you want a soft launch first.
- [ ] **EU trader status:** declare non-trader for a free extension with no selling, unless you meet the trader definition.

## Day 1: Package and repository readiness

- [ ] Commit the README tidy and confirm the working tree is clean on `main`.
- [ ] Update `manifest.json` name, description, and version.
- [ ] Add `LICENSE` (MIT) with the current year and your name.
- [ ] Add `PRIVACY.md` (see the outline below) and host it.
- [ ] Confirm the icon set is current: `icons/icon16.png`, `icon48.png`, `icon128.png`.
- [ ] Confirm no runtime code references the dev-only folders (`Plan/`, `.agents/`, `AGENTS.md`, `README.md`).
- [ ] Build the zip from an explicit runtime file list so docs and dev files never ship:

  ```bash
  zip -r screen-snap-1.1.0.zip \
    manifest.json background.js popup content capture editor icons styles fonts \
    -x "*.DS_Store" "*/.DS_Store"
  ```

- [ ] Inspect the zip with `unzip -l screen-snap-1.1.0.zip`: `manifest.json` must be at the root, and there must be no `.DS_Store`, `.git`, `Plan/`, `.agents/`, `AGENTS.md`, or `README.md`.
- [ ] Extract the zip to a clean folder and load it unpacked in Chrome.
- [ ] Test every capture mode, the editor, all export formats, and copy to clipboard.
- [ ] **Done when:** the extracted zip loads in Chrome with no errors in `chrome://extensions` and every mode works.

## Day 2: Store screenshots

- [ ] Capture the store screenshots (1 to 5, 1280x800 or 640x400, PNG or JPEG). Use a clean demo page with no real personal data:
  - Popup with the five capture modes.
  - Editor with rectangles, arrows, step markers, and text.
  - Blur or pixelate redaction in use.
  - Select-area overlay or delayed-capture countdown badge.
  - Export settings panel with Beautify.
- [ ] Check every image at full size: text is legible, no unwanted browser chrome, no personal data.
- [ ] Save the final files in a local `store-assets/screenshots/` folder and keep that folder out of the extension zip.
- [ ] **Done when:** five screenshots are the exact required size and show the real extension.

## Day 3: Promo assets and listing copy

- [ ] **Small promo tile** 440x280 (recommended).
- [ ] **Marquee promo tile** 1400x560 (optional, for featured placement).
- [ ] **Store icon** 128x128 comes from `icons/icon128.png`; confirm it is the current mark.
- [ ] **Short description:** the manifest description above.
- [ ] **Detailed description:** adapt the README feature list. Keep it factual and mention that the extension runs locally.
- [ ] **Support URL:** `https://github.com/rifkykurniawan/my-screenshot-app/issues`.
- [ ] **Homepage URL:** `https://github.com/rifkykurniawan/my-screenshot-app`.
- [ ] **Privacy policy URL:** the hosted `PRIVACY.md`.
- [ ] Review the copy for stale features. Do not mention Watermark, since that UI is not mounted.
- [ ] **Done when:** every asset is the exact required size, the copy matches the built version, and all URLs resolve.

## Day 4: Developer account and privacy practices

- [ ] Register at the Chrome Web Store Developer Dashboard, pay the one-time fee, verify the email, and enable 2-step verification.
- [ ] Complete any identity verification the account asks for.
- [ ] Create a new item and upload the zip.
- [ ] Fill the **Privacy** tab:
  - **Single purpose:** "Capture and annotate screenshots of the current tab or window."
  - **Permission justifications:** use the table below.
  - **Data usage:** state that screenshots, page content, and settings are processed and stored locally, and that nothing is transmitted off the device. Only write to the clipboard when the user clicks Copy.
  - **Remote code:** none.
  - **Privacy policy URL:** the hosted policy.
  - **Trader status:** non-trader, unless you sell or monetize the extension.
- [ ] Fill the **Store listing** tab with the Day 2 and Day 3 assets and copy.
- [ ] Fill the **Distribution** tab: Public, regions, free.
- [ ] **Done when:** the dashboard shows no missing required fields.

## Day 5: Pre-submission QA and submit

- [ ] Re-run the pre-submission checklist below against the exact zip you uploaded.
- [ ] Re-test the extracted zip in Chrome: all capture modes, the editor, export formats, and shortcuts.
- [ ] Upload a fresh zip if anything changed after the Day 4 upload.
- [ ] Submit for review and record the submission date and version.
- [ ] **Done when:** the dashboard status is Pending review and the uploaded version matches the tested zip.

## Review and post-publish

This starts after Day 5 and depends on Google's queue. It is not counted in the 5 working days.

- [ ] Monitor the dashboard and the developer email for the result.
- [ ] If rejected, fix the cited item and resubmit. Correct the package or listing rather than arguing with a policy issue.
- [ ] Once published, install from the store in a clean Chrome profile.
- [ ] Test all five capture modes, every shortcut, the editor, and every export format.
- [ ] Confirm the listing name, screenshots, privacy policy link, and version.
- [ ] Tag the release in git and keep the uploaded zip for rollback.
- [ ] Write down the update process: bump `manifest.json` version, re-zip, upload, submit.
- [ ] **Done when:** the public listing is live and a clean install passes the click-through.

## Privacy policy outline

`PRIVACY.md` should cover these points, in plain language:

1. What the extension does: captures screenshots of the current tab or window and lets the user annotate and save them.
2. What it accesses: the active tab's page content and the resulting screenshot, only when the user starts a capture. The clipboard is written only when the user clicks Copy. Settings and the latest editor state are stored locally with `chrome.storage`.
3. What it does not do: no external servers, no analytics, no ads, no remote code, no sale or sharing of data.
4. Permissions and their reasons.
5. Contact method: GitHub issues or an email address.
6. Effective date.

## Permission justifications

| Permission | Justification for the dashboard |
| :--- | :--- |
| `activeTab` | Capture the current tab only when the user clicks the extension or uses a capture shortcut. |
| `scripting` | Inject the area-select, delayed-capture, and full-page scripts into the active tab to take the screenshot. |
| `storage`, `unlimitedStorage` | Save user settings (delay, filename template, export format) and the current editor state locally. |
| `windows` | Capture the full browser window including docked DevTools. |
| `downloads` | Save the exported image when the user presses Save. |

## Pre-submission checklist

- [ ] `manifest.json` is at the root of the zip and the zip loads unpacked in Chrome.
- [ ] Version in `manifest.json` is higher than any previously uploaded build.
- [ ] No `.DS_Store`, `.git`, `Plan/`, `.agents/`, `AGENTS.md`, or `README.md` inside the zip.
- [ ] No `eval`, `new Function`, or remote script URLs in runtime files.
- [ ] No external network requests in the extension (the only URLs in runtime code are the Chrome Web Store blocklist and a demo placeholder).
- [ ] Every permission is used and has a justification.
- [ ] Privacy policy URL is public and loads without a login.
- [ ] Store screenshots are 1280x800 or 640x400 and show the real extension.
- [ ] Short description is 132 characters or fewer.
- [ ] Support and homepage URLs resolve.
- [ ] `chrome://extensions` shows no errors after loading the extracted zip.
- [ ] All five capture modes, copy, save, and the shortcut keys work in Chrome.

## Common rejection reasons to avoid

- Broad permissions without a clear justification. The manifest is already narrow; keep the justifications specific.
- Missing or unreachable privacy policy.
- Name or description that does not match the extension's actual behavior.
- Remote code or external scripts.
- Screenshots that show features that do not exist.
- A broken install or a feature that fails after reload.

## Risks and mitigations

| Risk | Mitigation |
| :--- | :--- |
| Review takes longer than expected | Submit early in the week and keep the unlisted build ready for testers. |
| `unlimitedStorage` or `windows` is questioned | The justification table explains both; the capture modes need them. |
| Screenshots look like generic marketing art | Use real captures from the app on a clean demo page. |
| Manifest name drift | Change the name once now, then keep the store listing, README, and UI aligned. |
| A broken update reaches users | Keep the prior zip; if needed, upload a higher version with the fix. |
| Privacy policy stale after a feature change | Update it in the same commit as any new data access. |

## Definition of done

- [ ] The zip is built from runtime files only and loads cleanly in Chrome.
- [ ] The store listing, privacy policy, and permission justifications are complete.
- [ ] The extension is submitted and approved.
- [ ] A clean install from the store passes the full click-through.

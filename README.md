# rgf-works: the permanent RGF Works QR link

Every printed RGF Works demo piece (QR review stand, keychain tags, job cards) has this address baked into its QR code:

    https://rfinlay.github.io/rgf-works/

A printed QR code can never be changed. This page can. It does one thing: it forwards the visitor to wherever
RGF Works lives right now.

## Where it points today

    https://rgfworks.com

rgfworks.com then forwards to the RGF Works page of the main site, `https://rgfglobalventures.com/works`.
Pointed there on 2026-12-29, when the domains went live.

## To move it again

1. Open `index.html`.
2. Replace `https://rgfworks.com` with the new address in all places it appears
   (the meta refresh, the canonical link, the script line and the fallback link).
3. Commit and push to `main`. GitHub Pages republishes in about a minute.

Every stand, tag and card already printed keeps working, with no reprint.

## Rules

- Never rename or delete this repo, and never rename the `rfinlay` GitHub account. Either one changes the address
  and kills every printed code.
- Keep the repo public. GitHub Pages on a free account only serves public repos.
- Do not point a custom domain at this repo. The address inside the printed codes is the github.io one.
- The page is marked `noindex` so it stays out of search results. The real site is the one that should rank.

## How it forwards

A meta refresh and a JavaScript redirect, both instant, plus a plain link for the rare browser that blocks both.
GitHub Pages cannot send a true server redirect, so this is the standard way to do it there.

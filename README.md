# joachimc.github.io

This repository serves static pages through GitHub Pages. It holds pages only.
It holds no code and no keys.

## What is here

| Path | Address | Source |
|---|---|---|
| `ironload/` | `https://joachimc.github.io/ironload/` | generated, see below |
| `trixy-steps/` | `https://joachimc.github.io/trixy-steps/` | copied, see below |
| `index.html` | `https://joachimc.github.io/` | edit here |

## Search engines

Every page carries `<meta name="robots" content="noindex">`. IronLoad is not in
the stores yet, so the pages stay out of search results. A store reviewer still
reaches them, because a reviewer opens the address directly.

Remove the line from `index.html` at launch. For the pages under `ironload/`,
set `BEFORE_LAUNCH=0` in `scripts/build-site.sh` in the IronLoad repository, then
build and publish again.

There is no `robots.txt` that blocks a crawler on purpose. A blocked crawler
never reads the page, so it never sees the `noindex` line.

## Do not edit the IronLoad pages here

A script builds everything under `ironload/` from Markdown in the IronLoad
repository. An edit here goes away at the next build.

To change a page, edit the Markdown in the IronLoad repository, then run:

    scripts/build-site.sh --publish /path/to/JoachimC.github.io

Commit and push in both repositories.

## Trixy Steps

`trixy-steps/oauth-client.json` is the sign-in document of the Trixy Steps app.
The Trixy identity service reads it when the app signs in. The source is
`docs/oauth-client.json` in the private `trixy-steps` repository. Change it
there, then copy it here. The app's address and redirect must stay equal to the
values in that repository's `AppClient.kt`.

`trixy-steps/index.html` is the short page that the document names as
`client_uri`. `trixy-steps/privacy.html` is the app's privacy policy, for the
Play health apps declaration. Edit both here. Keep the policy true to the app:
what it reads, where it sends it, and what it keeps.


# Draco Studio site

The root of https://draco-studioz.github.io/, served by GitHub Pages from `main`.

It holds the files that must sit at the root of a host: `app-ads.txt` for AdMob, `.well-known/assetlinks.json` and
`.well-known/apple-app-site-association` for links that open the apps, and the landing pages of IPassed's pack links
(`/pack/...`). Each file appears once its ids are known.

Everything but this file is generated from the IPassed app's repo; change it there. Another app that needs one of these
files shares them, so add it to the same generator.

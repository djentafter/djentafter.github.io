# Google AdMob · Teguh Gumelar

This repository hosts the public [app-ads.txt](app-ads.txt) declaration for mobile games published by Teguh Gumelar under Google AdMob publisher ID `pub-5080557275572026`.

Both Android and iOS listings can use the same developer website when they share this seller account. The current games are **Potion Sort: Alchemist Jam** and **Chrono-Bistro**.

## Publishing

Serve this repository at the root of the developer website. The [GitHub Pages user site](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) uses the repository name `<username>.github.io`. Publish from the root of the main branch.

Check that `/app-ads.txt` returns HTTP 200 and the plain-text seller record. Use the developer website homepage for the Google Play website and App Store marketing URL. Follow [Google's verification steps](https://support.google.com/admob/answer/9363762?hl=en) after linking the store listings.

## Maintenance

Keep one line per authorized seller relationship. Recheck the declaration against the publisher's AdMob account when sellers change. Adding another game with the same seller does not require a duplicate line. Keep app source, credentials, signing keys and private configuration outside this repository.

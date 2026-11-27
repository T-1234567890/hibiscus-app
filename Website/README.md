# Hibiscus website

This directory contains the static Hibiscus project website. It has no build step or runtime dependencies.

Preview it locally from the repository root:

```sh
cd Website
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

Download buttons link to the App Store. Update `downloadLabel`, `downloadHoverLabel`, and `downloadURL` in `site-config.js` to change their shared presentation and destination; keep the HTML fallback links and labels in sync.

The App Store screenshots in `assets/screenshots/` are the supplied final marketing artwork. The first page from the source set is intentionally omitted.

The [Hibiscus Film page](film/) shares the main site's header, footer, and typography. Its gallery uses finished Film exports. The three interface mockups use Apple's iPhone 18 Pro bezel with screenshots of Hibiscus Film. The artwork belongs to Apple and is subject to the [Apple Design Resources license](https://developer.apple.com/support/downloads/terms/apple-design-resources/Apple-Design-Resources-License-20230621-English.pdf). Use the composites to show the app interface and keep the device artwork with the mockup.

Both Film TestFlight buttons point to the [Hibiscus Film beta invitation](https://testflight.apple.com/join/hdHqVCAw). Update both links in `film/index.html` if the invitation URL changes.

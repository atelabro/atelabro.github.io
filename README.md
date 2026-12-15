# atelabro.github.io

GitHub Pages user site for AL4Bro. Hosts app-ads.txt, privacy policy, and support pages.

## Live URLs

- https://atelabro.github.io/ (AL4Bro developer profile: Miso the Cat, DuckOff, Cageri, Of Gods & Cities (live on the App Store; Google Play coming soon; Steam in development) and Dig Off in development, and cenaimbox.mk)
- https://atelabro.github.io/support.html (currently DuckOff support)
- https://atelabro.github.io/app-ads.txt (must stay at the root for AdMob)
- https://atelabro.github.io/duckoff/privacy.html
- https://atelabro.github.io/duckoff/support.html
- https://atelabro.github.io/cageri/
- https://atelabro.github.io/miso/privacy.html
- https://atelabro.github.io/miso-link/ (Miso the Cat store redirect: Android goes to Google Play, iOS to the App Store)
- https://atelabro.github.io/duckoff-link/ (DuckOff store redirect)
- https://atelabro.github.io/ogc-link/ (Of Gods & Cities store redirect: iOS goes to the App Store; Android goes to Google Play once `androidLive` is true, until then it shows the page)

## Store URLs in use

- DuckOff App Store privacy policy URL: `https://atelabro.github.io` (root). Apple only allows changing it with a new app version.
- DuckOff Google Play privacy policy URL: `https://atelabro.github.io/alab-game-common/` (separate repo).

## Pending

Root switched to the AL4Bro profile page on November 22, 2026. DuckOff's App Store Privacy Policy URL still points at the root (Apple only allows changing it with a new app version); the profile links to `duckoff/privacy.html` one click away.

1. With the next DuckOff iOS version, change its Privacy Policy URL in App Store Connect to `https://atelabro.github.io/duckoff/privacy.html`, and its support URL to `https://atelabro.github.io/duckoff/support.html` if it uses the root support page.
2. Keep `app-ads.txt` at the root.
3. Dig Off: the card plays `assets/digoff-loop.mp4` and opens `assets/digoff-gameplay.mp4` full screen. Replace both with newer gameplay videos as the game develops.
4. Of Gods & Cities: when Google Play approves 1.1.0, set `androidLive = true` in `ogc-link/index.html`, swap the "Coming soon to Google Play" span for a store link on the root profile and the game page.

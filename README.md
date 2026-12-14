# Journal – legal pages

Privacy Policy, Terms of Use and Support pages for the Journal app, served with GitHub Pages.

- English: https://baharatbas.github.io/journal-legal/
- Türkçe: https://baharatbas.github.io/journal-legal/tr/

## Forcing an app update (`version.json`)

The app reads this file and blocks itself when its version is lower than `minVersion`.

1. Raise `version` in the app's `app.json`, build and publish it.
2. Wait until the new version is live in that store (never set a number higher than what people can download, or what is under review).
3. Change `minVersion` for that platform here and push. It applies within about 10 minutes.

`ios.url` must be filled with the App Store link (`https://apps.apple.com/app/id…`) once the app exists; without it iOS is never blocked.

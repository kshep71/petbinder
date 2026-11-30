# PetBinder website

The support page (`index.html`) and privacy policy (`privacy.html`) for PetBinder, published with GitHub Pages.

Kept apart from the app's code so this repository can be public (free GitHub Pages needs a public repository) while the app stays private.

## Publish (one time)

1. In GitHub Desktop: **File › Add Local Repository…**, choose this folder, and create a repository when asked. Name it `petbinder`.
2. Commit, then **Publish repository**, and **untick "Keep this code private"**.
3. On github.com, open the repository › **Settings › Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute the site is live at:
   - Support URL: https://kshep71.github.io/petbinder/
   - Privacy Policy URL: https://kshep71.github.io/petbinder/privacy.html

Put those two URLs in App Store Connect (App Information › Privacy Policy URL, and the version's Support URL).

## Updating

Edit the HTML, commit and push; GitHub Pages republishes in a minute. Change the "Effective" date in `privacy.html` whenever the policy changes.

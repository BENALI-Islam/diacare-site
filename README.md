# DiaCare website

The marketing site for [DiaCare](https://github.com/T-Man-05/diacare), a diabetes management app built with Flutter and Django. It is a static page: `index.html`, `style.css` and the screenshots in `assets/`, with no build step.

Live at <https://benali-islam.github.io/diacare-site/>.

## Run it locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Updating the download

The download button points at the APK attached to a [DiaCare release](https://github.com/T-Man-05/diacare/releases). When a new version is released, update the version, size and SHA-256 in the Download section of `index.html` (the release also publishes a `.sha256` file).

## Credits

Screenshots are from the DiaCare app running against a local server with demo data. Fonts: Bricolage Grotesque, Figtree and Borel from Google Fonts.

## Licence

[MIT](LICENSE)

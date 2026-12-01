# App support and privacy pages

Static pages served by GitHub Pages. One folder per app; `style.css` at the root is shared.

```
index.html          list of apps
style.css           shared styles
mully/privacy.html
mully/support.html
```

## Adding an app

1. Create a folder named after the app in lower case, for example `newapp/`.
2. Copy `mully/privacy.html` and `mully/support.html` into it and rewrite the text for that app. Keep the `../style.css` link.
3. Add a section for the app to `index.html`.
4. Commit and push. The pages appear at `<site>/newapp/privacy.html` and `<site>/newapp/support.html`.

Never rename or move a published folder: its URLs are built into the shipped app and entered in App Store Connect.

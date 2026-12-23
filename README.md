# Apps by Aryan Jain

Support pages, terms and privacy policies for my apps, published with GitHub Pages at
https://aryanjain200425.github.io

## Layout

```
index.html            List of apps (the home page)
404.html              Page shown for a wrong link
assets/site.css       Styles shared by every page
waves/
  index.html          Waves support page      /waves/
  terms/index.html    Waves Terms of Service  /waves/terms/
  privacy/index.html  Waves Privacy Policy    /waves/privacy/
dusk/
  index.html          Dusk support page       /dusk/
  terms/index.html    Dusk Terms of Service   /dusk/terms/
  privacy/index.html  Dusk Privacy Policy     /dusk/privacy/
```

Each page lives in its own folder as `index.html`, so links are short (`/waves/terms/`).

## Adding another app

1. Copy the `waves` folder and rename it after the app, for example `spotter`.
2. In the new folder's three pages, replace the Waves details: the name, what the app collects and does, the links in the header and footer, and the date at the top.
3. Give the app its own color: add a rule like `.app-spotter { --accent: #22b07d; }` to `assets/site.css`, and change `class="app-waves"` to `class="app-spotter"` in the new pages.
4. Add a card for the app to `index.html`.
5. Commit and push. GitHub Pages updates the site within a minute or two.

## URLs for App Store Connect

| App | Support URL | Privacy Policy URL | Terms (EULA) |
| --- | --- | --- | --- |
| Waves | https://aryanjain200425.github.io/waves/ | https://aryanjain200425.github.io/waves/privacy/ | https://aryanjain200425.github.io/waves/terms/ |
| Dusk | https://aryanjain200425.github.io/dusk/ | https://aryanjain200425.github.io/dusk/privacy/ | https://aryanjain200425.github.io/dusk/terms/ |

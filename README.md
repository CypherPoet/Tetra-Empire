# Tetra Empire — Legal & Privacy

Static, self-contained legal/privacy pages for the iOS game **Tetra Empire**,
served via **GitHub Pages**. No build step (`.nojekyll`); each page has inline CSS.

## Live URLs
- Landing: `https://cypherpoet.github.io/Legal-Pages_Tetra-Empire/`
- Privacy Policy: `https://cypherpoet.github.io/Legal-Pages_Tetra-Empire/privacy/`

## Structure
```
.
├── .nojekyll            # serve HTML as-is (skip Jekyll)
├── index.html           # landing → Privacy Policy + Terms (Apple EULA)
└── privacy/
    └── index.html       # Privacy Policy (self-contained)
```

The Privacy Policy URL above is also the in-app link (Settings + paywall) and
the App Store Connect → App Privacy → Privacy Policy URL.

> Public repo (GitHub Pages on the Free plan requires it). The app's source lives
> in its own private repo. One repo per app — see the sibling folders under
> `~/Projects/App-Legal-Pages/`.

## Before submission
Replace the `[Your Name / Studio]` and `[contact email]` placeholders in
`privacy/index.html`, commit, and push (Pages redeploys automatically).

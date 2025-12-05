# Index.html Standalone Analysis

This document identifies which files are **NEEDED** and **NOT NEEDED** for `index.html` to run as a standalone page (without other inner pages of the project).

---

## ✅ FILES NEEDED for index.html to work standalone

### Core HTML File
- `index.html` (main file)

### CSS Files
- `assets/css/styles.774e20fc.css` (main stylesheet)

### JavaScript Files
- `assets/js/runtime_main.4d71f6d6.js`
- `assets/js/main.d2e0b824.js`
- `scripts/deactivateServiceWorker.js`

### Font Files
- `assets/fonts/Chivo-VariableFont_wght-9d619c1c485f7d2836137c6c9544a837.ttf`
- `assets/fonts/Chivo-Italic-VariableFont_wght-b08b2bba23b9a72c232d1186cc28e552.ttf`

### Image Files (directly referenced in HTML)
- `img/favicon.ico`
- `img/cardano-logo-blue.svg`
- `img/cardano-logo-white.svg`
- `img/cardano-white.svg`
- `img/dotted-icons/people.svg`
- `img/dotted-icons/purpose.svg`
- `img/dotted-icons/research.svg`
- `img/dotted-icons/technology.svg`
- `img/dotted-icons/opportunity.svg`
- `img/og/default.jpg` (for meta tags)

### Image Files (referenced in CSS for hero background)
- `assets/images/hero-header-welcome-fallback-e16bab9e43415939dc84d1f12709d4b7.jpg` (hero background fallback)

**Note:** The CSS references many other hero background images, but only the fallback is likely to load on index.html. However, you may want to keep all hero images in `assets/images/` if the JS dynamically loads them.

---

## ❌ FILES/DIRECTORIES NOT NEEDED for standalone index.html

### All Other HTML Pages (Inner Pages)
All these directories contain inner pages that are NOT needed:
- ❌ `ambassadors/`
- ❌ `archive/`
- ❌ `brand-assets/`
- ❌ `calculator/`
- ❌ `common-scams/`
- ❌ `community-code-of-conduct/`
- ❌ `constitution/`
- ❌ `contact/`
- ❌ `crewardcalculator/`
- ❌ `developers/`
- ❌ `discover-cardano/`
- ❌ `docs/`
- ❌ `downloads/`
- ❌ `entities/`
- ❌ `events/`
- ❌ `exchanges/`
- ❌ `genesis/`
- ❌ `governance/`
- ❌ `hardforks/`
- ❌ `insights/`
- ❌ `news/`
- ❌ `newsletter/`
- ❌ `ouroboros/`
- ❌ `research/`
- ❌ `signal-governance/`
- ❌ `stake-pool-delegation/`
- ❌ `stake-pool-operation/`
- ❌ `use-cases/`
- ❌ `what-is-ada/`
- ❌ `where-to-get-ada/`

### Unused Image Directories/Files
- ❌ `img/authors/` (not used on index.html)
- ❌ `img/brand-assets/` (not used on index.html)
- ❌ `img/discover/` (not used on index.html)
- ❌ `img/eras/` (not used on index.html)
- ❌ `img/events/` (not used on index.html)
- ❌ `img/flags/` (not used on index.html)
- ❌ `img/insights/` (not used on index.html)
- ❌ `img/logos/` (not used on index.html)
- ❌ `img/wallets/` (not used on index.html)
- ❌ Most files in `img/og/` except `default.jpg`
- ❌ Most files in `img/dotted-icons/` except the 5 icons listed above

### Unused Asset Files
- ❌ Other hero background images in `assets/images/` (if only showing the fallback)
  - `hero-header-ada-c36e91975ef7c8df6b02086c0d073720.webp`
  - `hero-header-braid-black-b0ff99e52672f4361825eda2f538c27e.svg`
  - `hero-header-braid-blue-22e5d4168891978d1a1835014fae2757.svg`
  - `hero-header-braid-red-blue-72887f1815b607ab1df9f4409ad801b0.svg`
  - `hero-header-dots-b281e4387b041f19fb67d4de7bd86725.webp`
  - `hero-header-dots-dark-cf2d4d951c3f4299aa4ffb7fdfef53e2.jpg`
  - `hero-header-fluid-blue-e8175cb804063900446a4d19b5a412fd.png`
  - `hero-header-overlap-cc14043ed0c5b74290a5120f4990aa14.png`
  - `hero-header-zoom-blue-red-ea4a8ce12723749171dd017b9ee19e40.svg`
  - `hero-header-zoom-full-5fcefe7ade49183e822861e2164d3392.png`
  - `hero-header-zoom-red-white-ffbccfae8ce630fd26640c9069c6edb0.png`
- ❌ Other images in `assets/images/` that are not referenced by index.html

---

## 📝 SUMMARY

### Keep These Directories:
```
✅ index.html
✅ assets/
   ✅ css/
   ✅ js/
   ✅ fonts/
   ✅ images/ (only the hero fallback image - or all if JS loads them)
✅ img/
   ✅ cardano-logo-blue.svg
   ✅ cardano-logo-white.svg
   ✅ cardano-white.svg
   ✅ dotted-icons/ (only 5 specific icons)
   ✅ favicon.ico
   ✅ og/ (only default.jpg)
✅ scripts/
```

### Delete These Directories:
```
❌ All page directories (ambassadors, archive, brand-assets, calculator, etc.)
❌ Unused image directories (img/authors, img/brand-assets, img/discover, etc.)
❌ Unused asset images (unless JS dynamically loads them)
```

---

## ⚠️ IMPORTANT NOTES

1. **JavaScript Dynamic Loading**: The JS files (`main.d2e0b824.js` and `runtime_main.4d71f6d6.js`) may dynamically load additional assets or images. You should test the page after removing files to ensure everything still works.

2. **Hero Background**: The hero section uses a background image loaded via CSS. Only the fallback image is guaranteed to load, but the JS might load others dynamically.

3. **External Links**: The index.html page contains many links to other pages (in navigation menus), but those pages don't need to exist for index.html itself to function. The links will just return 404 errors when clicked.

4. **RSS/Atom Feeds**: The HTML references `news/rss.xml` and `news/atom.xml`, but these are optional feed links and won't break the page if missing.

5. **External Resources**: The page loads external resources (Google Analytics, Google Tag Manager) which will work regardless of local files.

---

## 🧪 TESTING RECOMMENDATION

After removing unnecessary files:
1. Open `index.html` in a browser
2. Check browser console for 404 errors
3. Verify all images load correctly
4. Check that fonts are loading
5. Ensure CSS styling is intact
6. Test navigation menu (links will fail but page should still render)


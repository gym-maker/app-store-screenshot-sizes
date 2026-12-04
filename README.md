# App Store & Google Play screenshot sizes

Every screenshot, icon and graphic size the two stores accept, in one page and one JSON file.
Checked against Apple's and Google's official pages on **December 4, 2026**.

Machine-readable copy: [`sizes.json`](sizes.json). Found a change? Open an issue or a PR with the source link.

## App Store (iPhone and iPad)

Apple needs at least one iPhone set in the **6.3" slot**, plus a **13" iPad** set if your app runs on iPad.

| Device | Portrait (px) | Required? |
|---|---|---|
| iPhone 6.3" (Dynamic Island, medium) | 1206 × 2622 or 1179 × 2556 | **Yes** |
| iPhone 6.9" (Dynamic Island) | 1320 × 2868, 1290 × 2796 or 1260 × 2736 | No. Doesn't replace the 6.3" slot |
| iPhone 6.5" (Face ID) | 1242 × 2688 or 1284 × 2778 | Only if you have no 6.9" set |
| iPad 13" | 2064 × 2752 or 2048 × 2732 | If the app runs on iPad |

- Landscape: swap width and height.
- Up to 10 screenshots per size. PNG or JPEG. **No alpha channel.**
- From April 2027, apps built with the iOS 27.1 SDK or later also need iPhone Duo screenshots: 1398 × 2034 (outer display) and 2007 × 2853 (inner display).

## Google Play

| Asset | Rule |
|---|---|
| Phone screenshots | 2–8 images, PNG or JPEG (24-bit, no alpha), each side 320–3840 px, max 8 MB, long side at most 2.3× the short side. 1080 × 1920 works for 16:9 |
| Promotion eligibility | At least 4 screenshots at 1080 px or larger |
| Feature graphic | 1024 × 500, JPEG or 24-bit PNG, no alpha |
| App icon | 512 × 512 PNG |

## App icons

| Where | Size (px) |
|---|---|
| App Store | 1024 × 1024, no transparency |
| Google Play listing | 512 × 512 PNG |
| Android launcher (mipmap) | mdpi 48 · hdpi 72 · xhdpi 96 · xxhdpi 144 · xxxhdpi 192 |

## fastlane folder layout

```
fastlane/
├── screenshots/                     # deliver (App Store)
│   ├── en-US/
│   └── ko/
└── metadata/android/                # supply (Google Play)
    ├── en-US/images/
    │   ├── phoneScreenshots/
    │   ├── featureGraphic.png
    │   └── icon.png
    └── ko-KR/images/...
```

App Store and Google Play use different locale codes (`ko` vs `ko-KR`, `ja` vs `ja-JP`), so keep two separate trees.

## Why uploads get rejected

1. An alpha channel (transparency) in a screenshot or icon. Re-export as JPEG or flatten the PNG.
2. A size that isn't in the tables above, often off by a few pixels after a design tool export.
3. Fewer than 2 phone screenshots on Google Play.

## Check your files

- [Free size checker](https://shippack.app/check): drop your images in, it flags wrong sizes and alpha. Runs in the browser, nothing is uploaded.
- The same tables in [한국어](https://shippack.app/ko/sizes) · [日本語](https://shippack.app/ja/sizes) · [Español](https://shippack.app/es/sizes) · [Deutsch](https://shippack.app/de/sizes) · [Português](https://shippack.app/pt/sizes).

This list is maintained by the maker of [ShipPack](https://shippack.app), a browser tool that turns your app screenshots into all of the sizes above in fastlane folders. The list stays free and usable on its own.

## Sources

- Apple: [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications)
- Google: [Add preview assets to showcase your app](https://support.google.com/googleplay/android-developer/answer/9866151)

## License

[CC0 1.0](LICENSE). Copy it into your docs, wiki or tool, no credit needed.

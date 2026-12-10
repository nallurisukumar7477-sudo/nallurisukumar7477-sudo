# GitHub profile redesign — upload guide

Target repository: `nallurisukumar7477-sudo/nallurisukumar7477-sudo`

## Files to publish

Upload only these three files to the repository root:

- `README.md` — replaces the current profile README
- `profile-motion.gif` — animated header
- `section-rule.svg` — matching divider artwork

`PREVIEW.png` and `UPLOAD.md` are only for your reference. Do not upload them unless you want them visible in the repository.

## Steps

1. Extract this ZIP on your computer.
2. Open the profile repository on GitHub.
3. Edit the existing `README.md`, replace its complete contents with the new `README.md`, and commit.
4. Select **Add file → Upload files**.
5. Upload `profile-motion.gif` and `section-rule.svg` directly into the repository root (same level as `README.md`).
6. Commit to the `main` branch and refresh your GitHub profile.

Expected repository layout:

```text
nallurisukumar7477-sudo/
├── README.md
├── profile-motion.gif
└── section-rule.svg
```

The old SVG files can remain temporarily. The new README does not reference them, so they will not affect the redesign. Remove them only after confirming the new profile renders correctly.

## Actual limitations

GitHub profile READMEs cannot run custom JavaScript or react to the mouse pointer. The header therefore uses a self-hosted looping GIF for motion, not cursor-reactive particles.

# Word Garden public pages

The public privacy policy and support pages for **Word Garden** (باغِ واژه‌ها), a Farsi word game for children aged 2 to 6.

- `index.html`: short home page
- `privacy.html`: privacy policy (the same text the app shows in its grown-ups settings)
- `support.html`: support and FAQ
- `assets/`: pictures from the game, resized and converted to WebP by the build script

These pages are generated. Do not edit them by hand: change the text in the game's content pack, then run, from the game repo:

```sh
python3 Tools/build_site.py ../word-garden-pages
```

The pages use no scripts, web fonts, cookies or trackers.

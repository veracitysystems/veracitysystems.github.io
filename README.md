# veracitysystems.github.io

The website of Veracity Systems, a one-person software studio. It is plain static HTML and CSS with no build step.

- `index.html`: the page
- `style.css`: styles (follows the system light/dark setting)
- `logo.png`, `favicon.png`, `apple-touch-icon.png`: logo and icons (navy `#11202d`, green `#13d762`)
- `og.png`: social preview image (1200×630)
- `bam/privacy.html`: privacy policy for the BAM! Android app (linked from its Play listing)
- `bam/index.html`: how to join the BAM! closed test, with a playable drum kit; uses the fonts and `snd/` beside it, not `style.css`
- `bam/feature-graphic.jpg`: its social preview image
- `dice-duel/index.html`: how to join the Dice Duel test, with dice to roll; uses the images, font and `snd/` beside it, not `style.css`
- `dice-duel/privacy.html`: privacy policy for the Dice Duel Android app
- `dice-duel/feature-graphic.jpg`: its social preview image
- `dice-duel/Cinzel-OFL.txt`: the font's license, which has to stay with it

To preview it locally, run `npx serve .` (or open `index.html`). GitHub Pages serves the `master` branch root.

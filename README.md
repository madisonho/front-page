<div align="center">

# For The Plot

**A fun twist on the Christmas card.** Put you and your friends on the front page of a newspaper, then send it to them.

[![MIT](https://img.shields.io/badge/license-MIT-191919?style=flat-square)](LICENSE)
[![html: no build step](https://img.shields.io/badge/html-no%20build%20step-191919?style=flat-square)](index.html)

**Made by [@madsinmaking](https://www.instagram.com/madsinmaking/) on Instagram →**

<a href="https://www.instagram.com/madsinmaking/"><img src="docs/instagram.svg" height="28" alt="Instagram @madsinmaking"></a>

<img src="docs/screenshot.jpg" width="720" alt="For The Plot: a newspaper poster in a black frame, next to the photo and headline controls">

</div>

## Send it to your friends

Skip the usual holiday card this year and send your friends the front page instead.

1. **Pick your photos** from the year: the trip, the birthday, the blurry one everybody loves.
2. **Write the headline.** It starts with "Do it for *the plot*" and "2026 is a story we'll tell forever", or you can use your own inside joke.
3. **Send it.** Download the poster and drop it in the group chat, or print it and put it in the mail. It prints at 4 × 6 for a card, or 8 × 12 to frame as a gift.

Make one for the whole group, or a different front page for each friend.

## What it does

- Fits **one to four photos** on the page. Pick several at once and they fill the boxes in order.
- **Drag** a photo to move it, and **scroll or pinch** to zoom.
- Gives each photo its own look: **Original**, **Film**, **Black & white** or **Flash**.
- Lets you edit all the words: the small line, headline, italic words, tagline, newspaper name, city and date. Long headlines shrink to fit.
- Comes with white or newsprint paper, and black, white or oak frames to preview it in. The frame isn't part of the download.
- **Download poster** saves a 2400 × 3600 JPG, which is 8 × 12 inches at 300 DPI. The 2:3 shape also fits 4 × 6, 12 × 18 and 20 × 30 prints.
- Your photos stay in your browser. They're never uploaded.

In Instagram's and TikTok's built-in browsers, which block downloads, the finished poster opens on screen so you can press and hold to save it.

## Run your own copy

1. **Get the code.** Clone it:

   ```bash
   git clone https://github.com/madisonho/front-page.git
   ```

   Or click the green **Code** button above, choose **Download ZIP**, and unzip it.

2. **Open it.** Double-click `index.html`. It opens in your browser, with no install or server needed. (The fonts load from Google Fonts, so be online the first time.)

3. **Put it online (optional).** Import the repo on [Vercel](https://vercel.com/new) or any static host. There's no build step, so the default settings work.

## Make it yours

All in `index.html`:

- `DEFAULT` holds the words the poster starts with.
- `FILTERS` lists the photo looks, and `processImage()` is where each one is applied.
- `PAPERS` and `FRAMES` list the paper colors and frames.
- `slotRects()` sets the photo layouts, and `draw()` paints the whole poster.

## Files

- `index.html`: the whole app (no build step)

## Credits

- Fonts from [Google Fonts](https://fonts.google.com) (Newsreader, Libre Franklin, UnifrakturMaguntia), under the SIL Open Font License.
- The newspaper name on the poster is a placeholder you can change. This project isn't affiliated with or endorsed by any newspaper.

## License

[MIT](LICENSE). Made by [@madsinmaking](https://www.instagram.com/madsinmaking/). If you post something made with this, please tag so that I can see!

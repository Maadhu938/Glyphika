# Glyphika — ASCII Studio

A zero-dependency image and video ASCII art converter, with an iOS-inspired interface, locally bundled Figtree typeface, and charcoal-gray dark mode. No backend, database or API key is required.

## Run locally

Open `index.html` in a modern browser, keeping the `assets` folder beside it. You can also run a local web server:

```sh
python -m http.server 8000
```

Open http://localhost:8000. The separately delivered Glyphika.html contains the same app, with all fonts, the sample photograph, test video and guide video embedded for standalone offline use.

## Deploy on Vercel

1. Extract the ZIP and create a GitHub repository containing the files from the extracted ZIP (index.html, assets/, vercel.json, README.md).
2. Sign in at https://vercel.com, choose Add New Project, and import that repository.
3. Use the **Other** framework preset. Enable Override for Build Command and leave it empty; the output directory is the project root.
4. Click Deploy. Vercel assigns a URL.

Alternatively, open a terminal in the extracted project folder and run `npx vercel --prod` (requires Node.js, internet and a Vercel account). Do not upload the ZIP itself: deploy the extracted project directory with `index.html`, `assets/`, and `vercel.json` together.

## Features

- Reset settings restores conversion controls, export options and the default ASCII preview without removing uploaded media or changing the selected theme.
- Full colour, B&W, terminal green and inverted modes; original, ASCII and split previews.
- Cinematic glyph ramp, character density up to 260 columns, custom ramps, framing presets, auto trim dark borders, adjustable sharpness, brightness, contrast and saturation.
- Image and video uploads with a built-in six-second H.264 sample video under Try sample. Video preview becomes available as soon as the first frame is decoded.
- Percentile auto levels for images and a stable tonal range estimated asynchronously from representative video frames, without interrupting visible playback.
- PNG, TXT and browser-native video exports; optional 9:16 coding reel and progressive reveal.
- Persistent light/dark appearance, a frosted-glass sliding preview selector, coherent SVG action icons, and a 34-second 1080p, 30 FPS on-screen walkthrough video.

## Notes

- Supported file formats depend on your browser. Desktop Chrome/Edge are recommended.
- Video exports are silent, proceed in real time and require the tab to remain visible. Choose Auto to try MP4 then WebM, or select a preferred container when supported by the browser.
- The reel includes an illustrative coding animation, not an actual screen recording of an editor.
- A separate local decoder samples a few representative video frames in the background for stable contrast; the visible preview never seeks during that analysis. Very long videos, portrait formats and high character densities may be slower on phones.
- GIFs and other animated image types are treated as still image inputs. For animated conversions, use a supported video file.
- The tutorial is a captioned, animated studio demonstration, not a narration or a live screen recording.
- Conversion was tested on actual decoded MP4 frames with simulated media events and a separate decoder; encoder fallback was tested with simulated browser support. Browser-native video recording and live Vercel deployment still need end-to-end verification.

## Included assets and credits

- Figtree by The Figtree Project Authors, distributed under the SIL Open Font License 1.1 (assets/Figtree-OFL.txt).
- Sample eye photograph: Kookaaa, [Close up shot of the human eye, 9 August 2024](https://commons.wikimedia.org/wiki/File:Close_up_shot_of_the_human_eye,_9_August_2024.jpg), CC0 1.0. ASCII outputs are transformed from this sample. The photo, fonts, and tutorial are hosted locally with the website.

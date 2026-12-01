# Minstrel demo video

This folder holds the source of `docs/media/minstrel-demo.mp4`. The video is 36 s long, 1920x1080, 24 fps, with no audio. It is a [HyperFrames](https://hyperframes.heygen.com) composition: one HTML file and one GSAP timeline.

Each scene is a real screenshot of the running app, with a short caption. The screenshots are in `assets/screens/`. The app ran with `MINSTREL_FAKE_PROVIDERS=1`, so the takes are fake takes. No real key, no real account and no production data appear in the video.

## Take the screenshots again

1. Start a local Postgres database that matches `DATABASE_URL`. Docker is not required.
2. Run `pnpm --filter @minstrel/shared build`.
3. Run the migrations with `pnpm --filter @minstrel/api db:migrate`.
4. Start the API with the same environment as `apps/web/playwright.config.ts` (`MINSTREL_FAKE_PROVIDERS=1`).
5. Build the web app with `DEV_API_ORIGIN=http://localhost:4000` and start it on port 3000.
6. Open each page in a 1600x900 browser window with a device scale factor of 1.5. Save the screenshots in `assets/screens/`.

The steps for the user in the video are the same as the steps in `apps/web/e2e/make-song.spec.ts`: sign up, add a fake `kie` key, make a song, play a take, and open the Library.

## Render

Needs Node.js, ffmpeg and Chrome Headless Shell (`npx hyperframes@0.10.2 doctor` checks them). Run from this folder:

```sh
npx hyperframes@0.10.2 check                       # lint and layout check
npx hyperframes@0.10.2 preview                     # live preview in the browser
npx hyperframes@0.10.2 render -q standard -o /tmp/raw.mp4

# Make the small MP4 and the GIF that the main README shows
ffmpeg -i /tmp/raw.mp4 -r 24 -c:v libx264 -crf 32 -preset slow -pix_fmt yuv420p -movflags +faststart -an ../media/minstrel-demo.mp4
ffmpeg -i ../media/minstrel-demo.mp4 -vf "fps=5,scale=640:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=64:stats_mode=diff[p];[b][p]paletteuse=dither=bayer:bayer_scale=5" -loop 0 ../media/minstrel-demo.gif
```

The render is local. It needs no account. GSAP and the fonts are in `assets/`, so a render needs no network.

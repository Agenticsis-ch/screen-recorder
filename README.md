# Screen Recorder

A browser-based screen recorder with an optional camera overlay and microphone, for quick tutorials and walkthroughs.

**Live demo:** https://screen-recorder-dusky.vercel.app

## What it does

- Records your screen, a window or a browser tab, with optional microphone audio.
- Adds your camera as a picture-in-picture overlay (small, medium or large) or as a full-face layout.
- Optional camera background blur, a built-in background image, or a green-screen (chroma key) mode.
- Pause and resume while recording, then preview the result and download it as a WebM file.

## How it works and where your data goes

Everything runs in your browser. The app uses the standard browser APIs for screen capture (`getDisplayMedia`), camera and microphone (`getUserMedia`) and recording (`MediaRecorder`). Frames from the screen and the camera are combined on a canvas, and the recording is held in memory or, where the browser supports it, written straight to a file you choose.

- There is no backend, no account and no database. Recordings are not uploaded anywhere.
- Closing or refreshing the tab erases a recording that you have not downloaded.
- Background blur uses a small segmentation model (MediaPipe). Its runtime files are loaded from jsDelivr and the model file from Google Cloud Storage when you switch the feature on. Those requests do not contain your video.
- The page loads its fonts from Google Fonts, so Google sees an ordinary page request from your browser.
- The repository contains no analytics code.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # type-check and production build into dist/
npm run preview  # serve the production build
```

No environment variables are needed. Node.js 18 or newer is recommended.

## Stack

React 19, TypeScript, Vite, Tailwind CSS, MediaPipe Tasks Vision, lucide-react.

## Limitations

- Desktop browsers only. Chrome and Edge work best; in browsers without file streaming, the whole recording stays in memory and long sessions can slow down or crash.
- Output is WebM only, with no built-in MP4 export or trimming.
- Background blur and the background image need the model download and extra processing power; older machines may drop frames.
- There are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).

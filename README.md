# PyTutor • Embedded Zoom discussion prototype

This proof of concept explores how a learner could move from a tutoring interface into a live group discussion. It builds on the [Zoom Video SDK for web](https://developers.zoom.us/docs/video-sdk/web/).

## How it works

Trace initialization in [App.tsx](src/App.tsx), the media controls in [the video footer](src/feature/video/components/video-footer.tsx) and messages in [chat](src/feature/chat/chat.tsx). The footer also contains caption state.

The original startup flow can attempt to join a session automatically. Inspect [development settings](src/config/dev.ts) first. Use a dedicated test session and a server-issued signature. Keep signing secrets out of browser code.

## Local setup

```sh
npm ci && npm run build
```

## What you can inspect

The [original screen capture](https://github.com/user-attachments/assets/38910563-aaee-40e2-ab16-1c3a7da55c4a) illustrates the layout. The build command is for a local client bundle. No Zoom session, microphone or live transcript was used.

Local verification covered syntax in 110 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[SDK setup and screenshot at the original revision](https://github.com/thechenyuzhang/mit_media_lab_pytutor_zoom_poc/blob/ee2f9fb7cfd2fad77b435560703f2727f083387a/README.md)

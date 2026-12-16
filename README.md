# PyTutor · Embedded Zoom discussion prototype

This proof of concept explores how a learner could move from a tutoring interface into a live group discussion. It builds on the [Zoom Video SDK for web](https://developers.zoom.us/docs/video-sdk/web/).

[View the original discussion interface](https://github.com/user-attachments/assets/38910563-aaee-40e2-ab16-1c3a7da55c4a)

The MIT Media Lab PyTutor project provided the setting. A learner moving from solitary practice into a group session has to understand what other people can see and hear. This makes the state of the media controls as important as the connection itself.

## The handoff from tutoring to discussion

Consider a student who can explain a loop on paper but gets stuck when the loop runs. A discussion view could let the student ask a peer for a second explanation without leaving the learning environment.

The integration question is what the learner should see and control during that transition. The Zoom Video SDK provides the media primitives. This prototype connects the session lifecycle, media controls and conversation surface inside a web client.

| Moment | What to inspect |
|---|---|
| Enter the discussion | Which configuration selects the session? |
| Decide whether to speak | Can the learner see and change microphone state? |
| Follow the conversation | Where do chat and caption state appear? |
| Leave | What should happen to media and the previous tutoring context? |

## Trace the integration

Trace initialization in [App.tsx](src/App.tsx), the media controls in [the video footer](src/feature/video/components/video-footer.tsx) and messages in [chat](src/feature/chat/chat.tsx). The footer also contains caption state.

The original startup flow can attempt to join a session automatically. Inspect [development settings](src/config/dev.ts) first. Use a dedicated test session and a server-issued signature. Keep signing secrets out of browser code.

## Build the client

```sh
npm ci
npm run build
```

The local review covered source syntax, including the attachment type declarations. Building the client and joining a session are separate checks. No microphone, camera, live transcript or Zoom session was used. A follow-up study could measure whether learners can return to the original problem and explain the next step after a discussion.

[SDK setup and screenshot (archive)](https://github.com/thechenyuzhang/mit_media_lab_pytutor_zoom_poc/blob/ee2f9fb7cfd2fad77b435560703f2727f083387a/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)

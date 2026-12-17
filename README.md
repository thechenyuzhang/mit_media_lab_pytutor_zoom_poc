# PyTutor · Moving from private practice to a live Zoom discussion

A learner is tracing a loop and cannot explain why it runs one extra time. A classmate could help. If the discussion opens inside the tutor, at what point can the classmate see or hear the learner?

I explored that transition in a proof of concept for MIT Media Lab's PyTutor project. The [Zoom Video SDK for Web](https://developers.zoom.us/docs/video-sdk/web/) supplies the media and messaging APIs. The design question for the tutoring interface is how to make session entry, microphone use and camera use legible as separate choices.

[View the original discussion interface](https://github.com/user-attachments/assets/38910563-aaee-40e2-ab16-1c3a7da55c4a)

## Read the controls in the order a learner encounters them

| Moment | What the client does | What to verify with a learner |
|---|---|---|
| Open the page | [App initialization](src/App.tsx) attempts to join the configured session on mount | Can the learner anticipate who else will be present? |
| Speak | [Audio controls](src/feature/video/components/video-footer.tsx) distinguish starting audio from muting and unmuting | Can the learner tell when others can hear them? |
| Appear on camera | The footer starts or stops video independently | Is the current camera state clear after a permissions error? |
| Follow the discussion | [Chat](src/feature/chat/chat.tsx) handles messages and the footer listens for caption events | Can the learner follow the explanation without speaking? |
| Return to practice | The SDK provides a leave action | Does the original problem remain easy to find? |

A successful join alone gives no evidence that audio or video is active. The original startup flow can attempt a join before a learner clicks a control. I would put a preview and an explicit join decision before that call, then measure whether learners can predict their media state at each step.

## What would make this useful for learning?

After a peer discussion, return to the original loop and ask the student to predict the next iteration. Record whether they can explain the stopping condition and whether they can resume their work without reconstructing the problem. This is a study proposal. The repository documents a discussion client, and the learning outcome remains untested.

<details>
<summary>Inspect the integration and build the client</summary>

The original startup flow can attempt to join a session automatically. Inspect [development settings](src/config/dev.ts) first. Use a dedicated test session and a server-issued signature. Keep signing secrets out of browser code.

The [layout styles](src/feature/video/video.scss) control the video view. The [chat type declarations](src/feature/chat/chat-types.d.ts) allow a record with no file, a null attachment or a file descriptor.

```sh
npm ci
npm run build
```

The local review covered source syntax. A build, a live join and a permissions test are separate checks. No microphone, camera, live transcript or Zoom session was used in that review.

[Historical SDK setup and screenshot](https://github.com/thechenyuzhang/mit_media_lab_pytutor_zoom_poc/blob/ee2f9fb7cfd2fad77b435560703f2727f083387a/README.md) · [Zoom sample terms](LICENSE.md) · [Contribution guidelines](CONTRIBUTING.md)

Use the archived instructions for historical context only. Obtain signatures from a trusted backend and keep signing secrets out of client configuration.

</details>

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)

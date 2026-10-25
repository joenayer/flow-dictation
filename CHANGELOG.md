# Changelog

Android preview and desktop versions are separate. The latest Android
Preview is `2.3.15` (version code 25); the Windows desktop app in the same
release is `2.3.16`.

## Android 2.3.15 and Windows desktop 2.3.16 (2026-10-25)

Android:

- Dark theme that follows your phone's appearance by default, with light
  and dark options you can force.
- Optional live words: see your dictation appear while you talk (off by
  default; the final text is delivered exactly as before).
- The floating microphone now appears in apps whose message box only
  takes focus once you start typing, such as WhatsApp on a fresh chat.
- A bubble customisation page in Settings — transparency and size sliders
  and a colour picker, with a live preview — and the Customise buttons
  now lead straight to it.
- Speech model has its own page in Settings; the note recorder was
  redesigned; words are less likely to be cut at the start or end of a
  take.

Windows desktop (2.3.16):

- Clipped and garbled dictation fixed at the capture and typing layers,
  measured against real dictation history.
- Delivery into Electron apps (such as T3) can now be verified instead of
  sent unverified.
- The on-screen island gets its own Settings page with transparency,
  size, and colour controls and a live preview.
- Settings rebuilt into pages; Speech model has its own page.

[Release and downloads](https://github.com/joenayer/flow-releases/releases/tag/android-v2.3.15) |
[Android setup](android/INSTALL.md)

## Android 1.5.0 (2026-10-15)

- Replace the permanent bubble adjuster with pinch resizing and configurable
  gestures; allow smaller visible sizes with an accessible touch target.
- Default to Light appearance and retain Dark/System choices.
- Add microphone-level feedback and a visible transcription state.
- Process completed Parakeet phrases during recording and report timing stages.
- Preserve text through clipboard fallback when insertion fails or is uncertain.
- Import personal Wispr Flow words and corrections through a read-only Windows
  export helper and Android preview/confirmation flow.

[Release and APKs](https://github.com/joenayer/flow-releases/releases/tag/android-v1.5.0) |
[Android setup](android/INSTALL.md)

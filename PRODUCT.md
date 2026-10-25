# Product scope

Pellin turns English speech into editable text using models that run
on the user's device. The Android app is named **Pellin** and ships as a
preview build.

## Android 2.3.15

The Kotlin app supports Android 8 and later. Speech models run through
sherpa-onnx and download separately: recommended Parakeet TDT 0.6B v2 int8,
Moonshine Tiny English int8, Whisper Tiny.en, and Whisper Base.en. A small
Silero VAD detects pauses. Model loading is lazy, with pre-warming and a
configurable idle unload interval.

The app provides recording, pause/finish/discard, editable transcripts,
copy/share/export, searchable and editable history, voice notes, and privacy
settings. Dictation can stop on its own after a stretch of silence, and an
optional live preview can show words while you talk (off by default). The
optional floating talk button has its own Settings page with transparency
and size sliders, a colour picker and live preview, configurable gestures,
a microphone-level waveform, and processing feedback.
The app follows the system theme by default; Light and Dark can be forced.

Optional Accessibility integration detects supported text fields and attempts
insertion. Failed or unconfirmed insertion preserves the result in Pellin and
attempts a clipboard copy. Password and protected fields are excluded. This
does not promise compatibility with every app or keyboard.

Android vocabulary applies **Heard as** replacements after recognition. A
term-only entry and its saved Boost value currently do not influence the
recognizer. Suggestions from saved edits require confirmation. The Wispr Flow
helper transfers personal words and corrections, not snippets, history, or
team dictionaries. See [the vocabulary guide](android/docs/vocabulary.md).

Optional concise-prompt cleanup uses local text rules. It is off by default.
In the GitHub preview build, update checks and APK downloads use GitHub
Releases; Android asks the user to approve installation. Recognition does
not upload audio or transcripts.

## Desktop

Linux and Windows share a Python/PySide6 app with Dictate, History, Notes,
Dictionary, and Settings; recording controls, a meter, shortcuts, an
on-screen island, and transcript copy/insertion. The shipped Windows app
(2.3.16) offers seven speech models with Parakeet v3 as the recommended
default. Desktop dictionary behavior depends on the model adapter
and is separate from Android's replacement rules.

Linux X11 has a shortcut backend; Wayland global shortcuts are not implemented.
Windows ships with a per-user installer and is the packaged desktop build,
verified in daily use. See [Linux](docs/linux.md) and
[Windows](docs/windows.md) for prerequisites and limits.

## Product principles

- Make listening, paused, processing, and failure states clear.
- Preserve the transcript when insertion, saving, or processing fails.
- Explain permissions at the point a feature needs them.
- Keep recognition local and explain downloads, sharing, and clipboard use.
- Keep controls usable with enlarged text and accessible touch targets.
- Use measured results for performance and accuracy claims.
- Preserve package identity, signing compatibility, and user data on updates.

Physical-phone recognition accuracy, microphone behavior, and app compatibility
depend on the phone and target app. See [testing](docs/testing.md) for a checklist
that separates device testing from automated checks.

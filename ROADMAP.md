# Roadmap

This is a direction for future work, not a release promise. See the
[changelog](CHANGELOG.md) for released features and
[product scope](PRODUCT.md) for current behavior.

## Next: prove everyday dictation on real phones

- Use the [phone checklist](docs/testing.md#phone-checklist) on real devices and
  representative target apps, including Samsung Keyboard.
- Compare speech models with the same consented recordings. Report device,
  model, errors, memory use, and Stop-to-text time together.
- Test custom names with the original transcript visible. Document consistent
  mishearings and the effect of explicit **Heard as** corrections.
- Decide whether to implement actual recognizer vocabulary bias. Android's
  current term-only entries and Boost values do not provide it.
- Check permission denial/retry, background restrictions, changed text targets,
  clipboard failure, and update compatibility on physical phones.

## Play Store launch

- Finish the organization account setup and submit the Play listing. The
  declaration answers are prepared from the shipped build.
- Keep the public documents and the privacy policy matching the shipped
  build at every release.

## Wider reach

- Add the first non-English speech model. The catalog and language
  plumbing exist; every model shipped so far is English-only.
- Bring the optional S1-mini cleanup (by Superwhisper) to the desktop as
  a per-context choice — on for email, off for chat — off by default,
  with the rulebook output always kept as the fallback.

## Desktop improvements

- Implement supported Wayland global shortcuts with a clear fallback.
- Bring the Linux source fetch script up to the shipped standard: pinned
  checksums and safe activation, like the Android and Windows paths.
- Verify X11 focus handling, audio-device recovery, multiple monitors, and
  enlarged text in native Linux sessions.
- Offer an end-user Linux package after clean install, update, uninstall,
  and data-preservation checks.

## Distribution and project readiness

- Keep Android updates compatible with the established package and signing
  identity, and publish checksums with official releases.
- Preserve dependency and model licensing and redistribution terms.

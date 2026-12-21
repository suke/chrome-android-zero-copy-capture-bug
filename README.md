# chrome-android-zero-copy-capture-bug

Repro page for a Chrome on Android issue: with chrome://flags/#zero-copy-video-capture enabled, getUserMedia() camera tracks deliver different frame sizes and report getSettings() values inconsistent with the delivered frames.

- Page: https://suke.github.io/chrome-android-zero-copy-capture-bug/
- Issue: https://issues.chromium.org/issues/599271634

The camera stream is only rendered locally. No data is sent anywhere.

# Shift start check (React Native)

Makes sure the right worker starts a shift on a shared device. I put this together in TypeScript for React Native.

Worker captures at the tablet, match runs against the roster photo, and the shift starts.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Not production code. Review the thresholds before you ship anything.

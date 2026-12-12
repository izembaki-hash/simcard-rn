# React Native — SIM activation check

Verifies the buyer during SIM activation. This repo is the React Native version (TypeScript).

The customer takes a selfie that is matched to the ID scan before the number goes live.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Running it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## A few caveats

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Happy to take fixes — open an issue if something looks off.

# Maya AI Companion

A beginner-friendly Expo / React Native starter app.

## Features
- Friendly chat interface with sample replies (not a live AI service)
- Device text-to-speech playback using Expo Speech
- Non-explicit companion experience

## Build an Android APK
1. Install dependencies: `npm install`
2. Install EAS CLI: `npm install -g eas-cli`
3. Sign in: `eas login`
4. Build: `eas build --platform android --profile preview`

The preview profile is configured to produce an APK. A cloud build account is required.
The app currently uses sample replies, not a connected AI model. Do not put private API keys in the app.

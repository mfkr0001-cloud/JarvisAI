# JARVIZ AI — Android client

This folder adds a native Android WebView application around the existing OpenJarvis React frontend.
It does not package the Python inference server or a language model inside the APK.

## Build

The repository workflow **Build JARVIZ Android APK** builds the frontend into
`android/app/src/main/assets/www`, then builds the Android application. Run it from
GitHub Actions with **Actions → Build JARVIZ Android APK → Run workflow**.
The workflow publishes `JARVIZ-AI-debug.apk` and `JARVIZ-AI-Android.zip` as one
artifact named `JARVIZ-AI-Android`.

## First launch

1. Start the OpenJarvis API server on a computer or hosted service.
2. Make sure the phone can reach that server. A LAN server URL normally looks like
   `http://192.168.1.20:8000`; a public server should use HTTPS.
3. Open JARVIZ AI and enter the server URL. Enter an API key only when the server
   requires one.
4. Select an available model in the app before sending the first message.

The Android client uses the server's existing API, chat, agent, memory and tool
endpoints. Chat history and app settings are stored by the WebView on the phone.

## CORS

The default OpenJarvis CORS allowlist now includes
`https://appassets.androidplatform.net`, the local origin used by Android WebView.
If `OPENJARVIS_CORS_ORIGINS` is explicitly set in the server environment, add that
origin to the comma-separated list while retaining your other allowed origins.

## Voice and files

The Android shell requests microphone permission when the web app starts recording,
and supports the existing server-side transcription flow. Android browser speech
synthesis is used as a fallback for spoken responses when the server TTS endpoint
is not available. The file picker is exposed to the frontend for supported uploads.

## Security note

The first build permits HTTP connections because private LAN OpenJarvis servers
commonly use plain HTTP. Use HTTPS for a server exposed to the public internet.
Never enter an API key into a server URL or share it with an untrusted host.

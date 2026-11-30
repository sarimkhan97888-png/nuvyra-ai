# NUVYRA AI — Android starter

This repository builds a first Android APK for the NUVYRA AI project.

## Honest project status

- The Android chat UI and GitHub Actions APK build pipeline are included.
- The app has an offline demo response mode so the UI works without a network or API key.
- It can optionally call an OpenAI-compatible `/chat/completions` endpoint that you configure in Settings.
- **This is not yet a trained language model.** No API provider's model is being represented as NUVYRA's own model.
- The next milestone is selecting a small open-weight model, checking its licence and Android hardware requirements, then integrating it. Training a foundation model from zero requires substantial GPU compute and data; Termux is useful for project management/build triggering, not for training a modern LLM on a phone.

## Build APK with GitHub Actions

1. Create a new GitHub repository named `nuvyra-ai`.
2. Upload/push every file in this ZIP to the repository root (keep `.github/workflows/android.yml`).
3. Open the repository's **Actions** tab. The workflow runs on push; you can also select **Build NUVYRA Android APK** → **Run workflow**.
4. Open the completed run and download the `NUVYRA-AI-debug-apk` artifact. Extract it to get `app-debug.apk`.
5. Install the APK on Android. It is a debug-signed test build, not a Play Store release.

## Build from Termux (optional)

A full Android SDK/Gradle build directly on Android can be difficult and resource-heavy. The included GitHub Actions workflow is the recommended build path. Termux can push commits or trigger builds through GitHub; the APK artifact is downloaded from the Actions run.

## Optional compatible model endpoint

In the app, open **Settings** and enter:
- Base URL ending in `/v1` (the app appends `/chat/completions`)
- Model ID accepted by that endpoint
- API key, if required

The key is held in app memory only and is not saved to disk. Do not use an endpoint or key you do not trust. A compatible endpoint gives access to that provider's model; it does not transfer ownership of the model or its weights to NUVYRA.

## Project structure

- `app/` — Android app source
- `.github/workflows/android.yml` — automated APK build
- `docs/AI_DESIGN.md` — product and model roadmap
- `docs/PROMPT_DESIGN.md` — original NUVYRA behaviour prompt inspired by general design concepts in the supplied PDF

# NOVA AI — Android starter v1.0

A small native Android app with:
- Chat UI
- OpenAI-compatible Chat Completions API connection
- Local notes/memory stored in Android SharedPreferences
- User-selected text/Markdown file context through Android's document picker

## Build
1. Install Android Studio (current stable) on a computer.
2. Open this folder as an existing project.
3. Allow Gradle sync and install the Android SDK requested by the project (compile SDK 35).
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press Run. To create an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Configure
In NOVA:
- API endpoint: `https://api.openai.com/v1/chat/completions`
- Model: use a model available to your API account, for example `gpt-4.1-mini` if enabled.
- API key: paste your own key, then tap Save API settings.

The app also supports providers exposing an OpenAI-compatible Chat Completions endpoint. Change endpoint and model to match the provider's documentation.

## Privacy and limitations
- Notes, endpoint, model, and API key are stored locally in app preferences. This starter does not encrypt the API key; do not use it on a shared/untrusted phone.
- Selected file text is sent to the configured API provider when you send a message. Do not select sensitive documents unless you trust the provider and understand its data policy.
- The app does not scan the whole phone. Android's file picker grants access only to the document you select.
- Current file import supports plain text and Markdown. PDF/DOCX, folder indexing, semantic search, voice, background agents, and local on-device LLM are not included in v1.0.
- API usage may cost money. OpenAI API billing is separate from a ChatGPT subscription.
- Never publish your APK with a personal API key embedded in source code.

## Next development steps
1. Encrypt API credentials with Android Keystore.
2. Add PDF extraction and a searchable local document index.
3. Add persistent conversation history and memory search.
4. Add provider-specific adapters and optional local model support.
5. Add export/delete controls and a clear privacy dashboard.

## Build an APK using only your phone (GitHub Actions)
1. Create/sign in to a GitHub account in your phone browser.
2. Create a new empty repository named `nova-ai`.
3. Upload the contents of this project ZIP to the repository (extract the ZIP first; include the `.github` folder).
4. Open the repository's **Actions** tab and enable Actions if asked.
5. Wait for the workflow named **Build NOVA AI APK** to finish.
6. Open the completed workflow run, download the artifact `NOVA-AI-debug-APK`, extract it, and install `app-debug.apk`.
7. Android may ask you to allow installation from that browser/file manager.

This is a debug APK for personal testing, not a Play Store release. Keep your API key private.

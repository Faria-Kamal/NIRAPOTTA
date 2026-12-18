# Security and use

This Android project is an early prototype. Do not rely on it for emergencies or sign in with a real account. Before any deployment, replace the prototype password handling with managed authentication and verify database rules against the intended access model.

Keep any signing keystore and its passwords outside this repository and maintain a secure backup. If any historically committed signing material was used for a release, determine whether it was an upload key or an app-signing key before following the appropriate [Android recovery guidance](https://developer.android.com/studio/publish/app-signing).

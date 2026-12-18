# Alpha AI — Project Presentation Brief

## Vision
**Alpha AI** is a native Android personal AI assistant built around one core promise: **download once, think locally forever**. Every conversation, preference, and memory stays on the user's phone—working seamlessly even in Airplane Mode.

## Key Capabilities
- **Genuine On-Device LLM**: Powered by [Google LiteRT-LM 0.19.1](https://developers.google.com/edge/litert-lm/android) running `Qwen3-0.6B` (INT4, ~345 MB, Apache 2.0) locally via CPU/GPU.
- **Multilingual Natural Chat**: Automatic detection and natural replies in **Hindi**, **English**, and **Hinglish**.
- **Resilient Model Manager**: Adaptive RAM/storage/ABI check, HTTPS resumable download, pause/cancel/retry, SHA-256 verification, atomic move, and 10 accurate lifecycle states.
- **Session-Isolated Context**: Room-backed multi-chat history with search, rename, delete, regenerate, stop generation, and token-aware rolling context summaries.
- **User-Controlled Profile & Memory**: System Photo Picker avatar, language & style presets (`Friendly`, `Professional`, `Teacher`, `Concise`, `Detailed`, `Custom`), and explicit add/edit/delete memory controls.
- **Verified Cryptography**: Portable password backups (**PBKDF2WithHmacSHA256 + AES-256-GCM**) and device-bound backups (**Android Keystore AES-256-GCM**).
- **Modern Deep-Navy UI**: Jetpack Compose + Material 3 with Dark/Light/System themes, font choices, text scaling, and accent colors.

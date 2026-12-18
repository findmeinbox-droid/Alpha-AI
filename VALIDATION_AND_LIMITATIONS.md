# Alpha AI — Validation Status & Known Limitations Report

## 1. Honest Verification Status

| Category | Item | Status | Notes |
| :--- | :--- | :--- | :--- |
| **Source Code** | Native Kotlin + Compose + Room + DataStore + Keystore AES-256-GCM + OkHttp Downloader + LiteRT-LM 0.19.1 integration | **Code Implemented** | All 6 screens, ViewModel, DB, crypto, and unit tests written against verified official APIs. |
| **Build & Lint** | `gradle testDebugUnitTest lintDebug assembleDebug` | **Not Tested Locally** | Sandbox VM has JDK 17 only (no Android SDK, no Gradle binary, no outbound internet). Ready to run via `.github/workflows/build-apk.yml`. |
| **Unit Tests** | `LanguageAndContextManagerTest`, `BackupCryptoManagerTest`, `Sha256VerifierTest` | **Not Executed Locally** | Configured to run automatically in GitHub Actions before `assembleDebug`. |
| **Physical Device** | Real model download (~345 MB), SHA-256 verification, Airplane Mode inference (Hindi/English/Hinglish) on Android 15 (6 GB RAM) | **Not Tested** | Requires installing the GitHub Actions-built `app-debug.apk` on a physical Android device. |

## 2. Known Limitations & Design Trade-offs

1. **APK Not Compiled in Sandbox**: Because this environment has no Android SDK or internet access, the `.apk` binary and its SHA-256 checksum must be generated using the included GitHub Actions workflow.
2. **CPU Baseline Default**: `Backend.CPU()` is enabled by default for broad Android compatibility; `Backend.GPU()` (OpenCL) is an opt-in toggle in AI Model Manager with automatic fallback to CPU if OpenCL initialization fails.
3. **0.6B Model Reasoning Depth**: `Qwen3-0.6B_dynamic_wi4b32_afp32.litertlm` is optimized for speed and 6 GB RAM headroom; complex multi-step coding or deep factual trivia will be less capable than large cloud models.
4. **Context Window**: Limited to 4,096 tokens. Long chats automatically keep recent turns and condense older turns into a local rolling summary.

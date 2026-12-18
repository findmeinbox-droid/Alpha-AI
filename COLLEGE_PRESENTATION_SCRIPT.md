# Alpha AI — College Presentation & Viva Guide (Hinglish + English)

## 1. Best Tech Stack Choice (Kyun Yeh Stack Best Hai?)

| Layer | Chosen Technology | Why It Is Best for All Mobile Devices |
| :--- | :--- | :--- |
| **Language & UI** | **Kotlin + Jetpack Compose + Material 3** | Native Android speed, smooth 60fps animations, low battery/CPU overhead compared to heavy web wrappers. |
| **Offline AI Engine** | **[Google LiteRT-LM (`0.19.1`)](https://developers.google.com/edge/litert-lm/android)** | Google's official edge LLM runtime with XNNPACK (CPU) + OpenCL (GPU) acceleration, KV-cache management, and streaming. |
| **AI Model** | **[Qwen3 0.6B INT4](https://huggingface.co/litert-community/Qwen3-0.6B)** (~345 MB) | INT4 quantization shrinks RAM usage so even 4–6 GB RAM Android phones run it smoothly without crashing. |
| **Local Storage** | **Room SQLite + Jetpack DataStore** | Instant local search, zero server dependency, persistent multi-session chat history. |
| **Security** | **Android Keystore + AES-256-GCM + PBKDF2** | Industry-standard authenticated encryption for local backups; `allowBackup="false"` prevents cloud leaks. |

## 2. Live 3-Minute Demo Flow (Presentation Ke Liye)

1. **Slide / Intro (30 sec):** Explain the problem — cloud AI apps need internet and send private user data to external servers. **Alpha AI** solves this by running an actual quantized LLM locally on the phone.
2. **Model Setup & Device Check (45 sec):** Open **AI Model Manager** and show live RAM/storage/ABI compatibility check + SHA-256 checksum verification + 10-state lifecycle (`Ready`).
3. **Airplane Mode Live Test (60 sec):** Turn ON **Airplane Mode** in front of the judges. Ask:
   - English: *"Explain cloud computing in 3 bullet points."*
   - Hinglish: *"Mujhe recursion simple example ke saath samjhao."*
   - Hindi: *"भारत के बारे में 2 रोचक तथ्य बताएं।"*
4. **Privacy, Memory & Encrypted Backup (45 sec):** Show **Profile & Memory** (user-controlled personalization) and **Settings → Export Backup** (AES-256-GCM).

## 3. Common Viva Questions & Crisp Answers

- **Q: Kya yeh fake rule-based chatbot hai ya real AI?**
  - **A:** Real quantized Transformer LLM (`Qwen3-0.6B` INT4 in `.litertlm` format) running on Google LiteRT-LM C++/JNI engine. Zero hardcoded replies.
- **Q: Sabhi phones pe fast kaise chalta hai?**
  - **A:** Humne 4-bit quantization (`INT4`, ~345 MB) aur `Backend.CPU()` (XNNPACK) ko baseline rakha hai, with optional OpenCL GPU acceleration aur token-aware context window trimming (4,096 tokens).
- **Q: Future updates aur bug fixes kaise manage honge?**
  - **A:** Clean MVVM + Repository architecture hai—UI, Room DB, Model Downloader, aur LiteRT-LM Engine alag-alag modules mein hain. GitHub Actions CI (`build-apk.yml`) har push par unit tests, lint, aur naya APK automatically build karta hai.

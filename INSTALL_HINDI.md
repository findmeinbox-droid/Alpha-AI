# Alpha AI — सरल हिंदी इंस्टॉलेशन गाइड (Hindi Installation Guide)

Alpha AI एक प्राइवेसी-फर्स्ट, ऑफलाइन Android AI असिस्टेंट है। एक बार मॉडल डाउनलोड करने के बाद यह बिना इंटरनेट (Airplane Mode में भी) आपके फोन पर चलता है।

## 1. अपने फोन से ही APK कैसे बनाएं (बिना कंप्यूटर के)

1. अपने फोन के ब्राउज़र में [GitHub](https://github.com) खोलें और लॉग-इन करें।
2. एक नया Repository बनाएं (जैसे `alpha-ai-android`) और `AlphaAI` फोल्डर की सभी फाइलें (`.github/workflows/build-apk.yml` सहित) अपलोड करें।
3. Repository में **Actions** टैब पर टैप करें।
4. **Build Alpha AI Debug APK** चुनें और **Run workflow** पर क्लिक करें।
5. 3–5 मिनट में बिल्ड पूरा होने पर नीचे **Artifacts** से **AlphaAI-debug-apk** डाउनलोड करें।
6. ZIP फाइल को अनज़िप करें और `app-debug.apk` पर टैप करके इंस्टॉल करें (यदि फोन पूछे, तो *Install unknown apps* की अनुमति दें)।

## 2. पहली बार ऑफलाइन AI मॉडल सेटअप करें

1. **Alpha AI** ऐप खोलें।
2. मुख्य स्क्रीन पर **Download Offline Model** (या ऊपर स्टेटस चिप → **AI Model Manager**) पर टैप करें।
3. ऐप आपके फोन की RAM और स्टोरेज की जांच करेगा।
4. **Download Model** पर टैप करें (~345 MB, Qwen3 0.6B INT4 मॉडल Wi-Fi या मोबाइल डेटा से डाउनलोड होगा)।
5. डाउनलोड पूरा होने पर ऐप अपने-आप SHA-256 चेकसम की जांच करेगा, मॉडल को लोड करेगा और एक असली टेस्ट जवाब चलाकर **Ready** दिखाएगा।

## 3. ऑफलाइन टेस्ट (Airplane Mode टेस्ट)

1. अपने फोन में **Airplane Mode (हवाई जहाज मोड)** ऑन करें।
2. Alpha AI में वापस जाएं और हिंदी, अंग्रेज़ी या हिंग्लिश में कोई सवाल पूछें (जैसे: *"Namaste, mujhe machine learning simple example ke saath samjhao"*).
3. बिना इंटरनेट के भी Alpha AI आपके फोन के प्रोसेसर पर पूरा जवाब तैयार करेगा।

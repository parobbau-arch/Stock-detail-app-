Stock Details ऐप – APK बनाने के निर्देश
=========================================
ऐप पूरी तरह ऑफ़लाइन चलता है (PDF पढ़ने की लाइब्रेरी अंदर ही है)।
APK बनाने के लिए कंप्यूटर (Windows/Mac) चाहिए।

एक बार का सेटअप
1. Node.js (nodejs.org) और Android Studio (developer.android.com/studio) इंस्टॉल करें।
2. इस ज़िप को खोलें। उस फ़ोल्डर में Terminal / Command Prompt खोलें।

APK बनाना
3.  npm install
4.  npx cap add android
5.  npx cap sync android
6.  npx cap open android      (Android Studio खुलेगा, Gradle पूरा होने दें)
7.  Android Studio में: Build > Build Bundle(s) / APK(s) > Build APK(s)
8.  नीचे संदेश में "locate" दबाएँ। फ़ाइल app-debug.apk फ़ोन में भेजकर इंस्टॉल करें
    (फ़ोन में "अज्ञात स्रोत से इंस्टॉल" की अनुमति देनी होगी)।

ऐप में उपयोग
- "PDF जोड़ें" दबाकर A–L और L–Z दोनों PDF एक साथ चुनें।
- रोज़ नई तारीख की PDF जोड़ने पर पुराना डेटा अपने आप बदल जाता है।
- सर्च में दवा का नाम या बैच नंबर लिखें; Near Expiry टैब में 3/6/12 माह की लिस्ट है।

सर्वर सिंक (लोन/स्टॉक सभी फ़ोन में अपने आप) के लिए SERVER_SETUP_HI.txt देखें।

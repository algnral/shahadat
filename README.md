# 🎓 نظام إصدار شهادات الدورات التدريبية

تطبيق ويب احترافي مبني بـ React.js + Tailwind CSS + Firebase

---

## 📁 هيكل المشروع

```
src/
├── config/
│   └── firebase.js              ← إعدادات Firebase
├── hooks/
│   └── useFirebase.js           ← Custom hooks للتفاعل مع قاعدة البيانات
├── utils/
│   └── certUtils.js             ← أدوات توليد الشهادات (Canvas + PDF)
├── components/
│   ├── Admin/
│   │   └── TemplateManager.jsx  ← إدارة القوالب وإحداثياتها
│   ├── Certificate/
│   │   └── IssueCertificate.jsx ← واجهة إصدار الشهادات
│   └── Records/
│       └── CertificateRecords.jsx ← سجل الشهادات
└── App.jsx                      ← التطبيق الرئيسي
```

---

## 🚀 خطوات الإعداد

### 1. تثبيت المتطلبات

```bash
npm install
```

### 2. إعداد Firebase

1. اذهب إلى [Firebase Console](https://console.firebase.google.com)
2. أنشئ مشروعاً جديداً
3. فعّل هذه الخدمات:
   - **Firestore Database** (ابدأ بـ Production mode)
   - **Storage**
   - **Authentication** (Email/Password)
4. انسخ إعدادات المشروع من `⚙️ Project Settings > Your Apps`
5. الصق القيم في `src/config/firebase.js`:

```js
const firebaseConfig = {
  apiKey:            "AIza...",
  authDomain:        "my-project.firebaseapp.com",
  projectId:         "my-project",
  storageBucket:     "my-project.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123:web:abc123"
};
```

### 3. رفع قواعد الأمان

**Firestore Rules:**
```
Firebase Console → Firestore → Rules → انسخ محتوى firestore.rules
```

**Storage Rules:**
```
Firebase Console → Storage → Rules → انسخ محتوى storage.rules
```

### 4. CORS لـ Storage (مطلوب للـ Canvas)

أنشئ ملف `cors.json`:
```json
[
  {
    "origin": ["*"],
    "method": ["GET"],
    "maxAgeSeconds": 3600
  }
]
```

ثم نفّذ (يتطلب Google Cloud SDK):
```bash
gsutil cors set cors.json gs://YOUR_PROJECT_ID.appspot.com
```

### 5. تشغيل التطبيق

```bash
npm run dev
```

---

## 🗄️ هيكل قاعدة البيانات (Firestore)

### مجموعة `certificates`
```
{
  certificateId:  "CERT-2024-ABC123",
  studentName:    "أحمد محمد",
  lang:           "ar",              // "ar" | "en"
  issueDate:      "2024-01-01T...",
  expiryDate:     "2025-01-01T...",
  imageUrl:       "https://storage.../certificates/CERT-2024-ABC123.png",
  templateId:     "ar",
  createdAt:      Timestamp
}
```

### مجموعة `templates`
```
// Document ID = "ar" أو "en"
{
  lang:     "ar",
  imageUrl: "https://storage.../templates/ar_template.png",
  coords: {
    nameX: 600, nameY: 380,
    dateX: 400, dateY: 500,
    idX:   700, idY:   560,
    photoX: 80, photoY: 220, photoSize: 160,
    nameColor: "#1a1a2e",
    dateColor: "#555555",
    idColor:   "#888888"
  },
  updatedAt: Timestamp
}
```

---

## 📦 المكتبات المستخدمة

| المكتبة | الغرض |
|---------|--------|
| `firebase` | قاعدة البيانات والتخزين |
| `react` | واجهة المستخدم |
| `tailwindcss` | التصميم |
| `jspdf` | تحويل الشهادة إلى PDF |
| `Canvas API` | دمج البيانات على صورة القالب (مدمج في المتصفح) |

---

## 🔒 ملاحظات الأمان

- لا ترفع `firebase.js` مع مفاتيح حقيقية إلى GitHub
- استخدم `.env.local` لتخزين المتغيرات البيئية:
  ```
  VITE_FIREBASE_API_KEY=AIza...
  VITE_FIREBASE_PROJECT_ID=my-project
  ```
- فعّل Authentication قبل النشر في الإنتاج

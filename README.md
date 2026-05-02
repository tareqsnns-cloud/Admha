# ادمها — تطبيق React Native (Expo)

> حفظ النعمة .. واستمرار الأثر 🌿

---

## 📁 هيكل المشروع

```
admha/
├── App.js                          ← نقطة البداية
├── app.json                        ← إعدادات Expo
├── eas.json                        ← إعدادات بناء الـ APK
├── package.json
├── babel.config.js
└── src/
    ├── theme/
    │   └── index.js                ← الألوان والأظلال
    ├── navigation/
    │   └── AppNavigator.js         ← التنقل بين الشاشات
    └── screens/
        ├── SplashScreen.js         ← شاشة البداية
        ├── LoginScreen.js          ← تسجيل الدخول
        ├── HomeScreen.js           ← الرئيسية
        ├── AddScreen.js            ← إضافة نعمة
        ├── AvailableScreen.js      ← النعم المتاحة
        ├── OrdersScreen.js         ← طلباتي
        └── NotificationsScreen.js  ← الإشعارات
```

---

## 🚀 طريقة التشغيل

### المتطلبات
- Node.js 18+
- npm أو yarn
- Expo Go (من متجر Google Play أو App Store)

### خطوات التثبيت

```bash
# 1. فك ضغط المجلد وادخل إليه
cd admha

# 2. ثبّت المكتبات
npm install

# 3. شغّل المشروع
npm start
# أو
npx expo start
```

### تشغيل على الجوال (الأسرع)
1. ثبّت **Expo Go** من Google Play
2. شغّل `npm start`
3. امسح QR Code اللي يظهر في التيرمنال

---

## 📦 بناء APK (لتثبيته بدون Play Store)

```bash
# 1. ثبّت EAS CLI
npm install -g eas-cli

# 2. سجّل دخول Expo
eas login

# 3. ابنِ الـ APK
eas build --platform android --profile preview
```

بعد الانتهاء راح تجيك رابط لتنزيل الـ APK مباشرة.

---

## 🏪 نشر في Google Play Store

```bash
# بناء AAB (مطلوب للمتجر)
eas build --platform android --profile production

# رفع للمتجر
eas submit --platform android
```

---

## 🎨 تخصيص الألوان

كل الألوان في ملف واحد:
```
src/theme/index.js
```

---

## 📱 الشاشات

| الشاشة | الوصف |
|--------|-------|
| SplashScreen | شاشة البداية مع الأنيميشن |
| LoginScreen | تسجيل دخول برقم الجوال |
| HomeScreen | الرئيسية + FAB + إحصائيات |
| AddScreen | نموذج إضافة نعمة جديدة |
| AvailableScreen | قائمة النعم مع بحث وفلاتر |
| OrdersScreen | طلباتي / تبرعاتي + تقدم الطلب |
| NotificationsScreen | الإشعارات |

---

## 🔧 المكتبات المستخدمة

- **Expo** — إطار العمل الأساسي
- **React Navigation** — التنقل بين الشاشات
- **React Native** — واجهة المستخدم

---

بالتوفيق! 🌿

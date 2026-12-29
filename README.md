<div dir="rtl" align="right">

# CHIZEN — مركز التحميل الرسمي

روابط التحميل المباشرة لأحدث إصدارات تطبيق العملاء **CHIZEN** وتطبيق الإدارة **CHIZEN Admin** وتطبيق إدارة التوصيل **CHIZEN Food**.

---

## 🛍️ تطبيق العملاء — CHIZEN 1.9.0

### 📱 أندرويد (APK)

| المعمارية | الملف | رابط التحميل المباشر |
| --- | --- | --- |
| arm64-v8a (الأحدث) | `CHIZEN-1.9.0-arm64-v8a.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.9.0/CHIZEN-1.9.0-arm64-v8a.apk) |
| armeabi-v7a (أجهزة 32-bit) | `CHIZEN-1.9.0-armeabi-v7a.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.9.0/CHIZEN-1.9.0-armeabi-v7a.apk) |
| x86_64 (محاكيات / أجهزة Intel) | `CHIZEN-1.9.0-x86_64.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.9.0/CHIZEN-1.9.0-x86_64.apk) |

### 💻 ويندوز (Windows 10/11 — 64-bit)

| النوع | الملف | رابط التحميل المباشر |
| --- | --- | --- |
| مثبّت (Setup) | `CHIZEN-Setup-1.9.0.exe` | [تحميل المثبّت](https://github.com/hzgmi/chizen-downloads/releases/download/v1.9.0-windows/CHIZEN-Setup-1.9.0.exe) |
| نسخة محمولة (Portable) | `CHIZEN-1.9.0-windows-portable.zip` | [تحميل ZIP](https://github.com/hzgmi/chizen-downloads/releases/download/v1.9.0-windows/CHIZEN-1.9.0-windows-portable.zip) |

> **كيف تختار نسخة أندرويد؟** اختر `arm64-v8a` لمعظم الهواتف الحديثة، و`armeabi-v7a` للهواتف القديمة (32-bit)، و`x86_64` للمحاكيات والأجهزة العاملة بمعالجات Intel.

> **جديد 1.9.0:** تحديد منطقة التوصيل تلقائياً في إتمام الشراء من الموقع الحي أو المحفوظ على الخريطة مع تبسيط قسم التسليم وعرض ملخص المنطقة والخريطة المصغرة، وعرض جميع الأسعار بعملة العرض المختارة من الإعدادات (ريال يمني / سعودي / دولار) في كل التطبيق مع إظهار العملتين الأخريين كأسعار مساعدة.

> **ملاحظة إصدار 1.8.0:** فصل إتمام الشراء بين «السوق العام» و«شيزن فود» مع احتساب توصيل شيزن فود تلقائياً وعنوان يدوي وخريطة تسليم.

> **ملاحظة إصدار 1.7.0:** عزل توصيل «شيزن فود» عن رسوم توصيل السوق حسب مناطق عدن، مع صور الأقسام الحية.

---

## 🛠️ تطبيق الإدارة — CHIZEN Admin 1.6.3

### 📱 أندرويد (APK)

| المعمارية | الملف | رابط التحميل المباشر |
| --- | --- | --- |
| arm64-v8a (الأحدث) | `CHIZEN-Admin-1.6.3-arm64-v8a.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.6.3-admin/CHIZEN-Admin-1.6.3-arm64-v8a.apk) |
| armeabi-v7a (أجهزة 32-bit) | `CHIZEN-Admin-1.6.3-armeabi-v7a.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.6.3-admin/CHIZEN-Admin-1.6.3-armeabi-v7a.apk) |
| x86_64 (محاكيات / أجهزة Intel) | `CHIZEN-Admin-1.6.3-x86_64.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.6.3-admin/CHIZEN-Admin-1.6.3-x86_64.apk) |

### 💻 ويندوز (Windows 10/11 — 64-bit)

| النوع | الملف | رابط التحميل المباشر |
| --- | --- | --- |
| مثبّت (Setup) | `CHIZEN-Admin-Setup-1.6.3.exe` | [تحميل المثبّت](https://github.com/hzgmi/chizen-downloads/releases/download/v1.6.3-admin-windows/CHIZEN-Admin-Setup-1.6.3.exe) |
| نسخة محمولة (Portable) | `CHIZEN-Admin-1.6.3-windows-portable.zip` | [تحميل ZIP](https://github.com/hzgmi/chizen-downloads/releases/download/v1.6.3-admin-windows/CHIZEN-Admin-1.6.3-windows-portable.zip) |

> **إصلاح 1.6.3 (ويندوز):** منع انهيار التطبيق عند فشل أي عملية معاملة Firestore (runTransaction) — مثل معالجة طلب نقاط غير صالح أو أي إجراء يُرجع استثناءً داخل المعاملة — عبر حماية TransactionStoreResult من قراءة قائمة أوامر فارغة (null).

> **إصلاح 1.6.2 (ويندوز):** منع انهيار التطبيق عند تأكيد الدفع أو أي زر يعتمد على معاملات Firestore (runTransaction) — توحيد مفتاح تخزين نسخة Firestore في مسار فك الترميز ومنع إعادة ضبط الإعدادات على نسخة قيد التشغيل، مع إصلاح انتقال مرحلة التنفيذ في تأكيد الدفع.

> **إصلاح 1.6.1 (ويندوز):** منع انهيار تطبيق الإدارة عند تسجيل الدخول — تعطيل قاعدة البيانات المحلية LevelDB في Firestore (لمنع تعارض قفل الملف مع تطبيق العملاء) وتعطيل قنوات EventChannels في Firebase Auth وFirestore مع استقصاء دوري آمن.

> **ملاحظة:** تطبيق الإدارة منفصل تماماً عن تطبيق العملاء «CHIZEN» وله مستودع خاص به، ويسجّل الدخول بحسابات الإدارة فقط.

---

## 🍔 تطبيق إدارة التوصيل — CHIZEN Food 1.1.0

### 📱 أندرويد (APK)

| المعمارية | الملف | رابط التحميل المباشر |
| --- | --- | --- |
| arm64-v8a (الأحدث) | `CHIZEN-Food-1.1.0-arm64-v8a.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.1.0-food/CHIZEN-Food-1.1.0-arm64-v8a.apk) |
| armeabi-v7a (أجهزة 32-bit) | `CHIZEN-Food-1.1.0-armeabi-v7a.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.1.0-food/CHIZEN-Food-1.1.0-armeabi-v7a.apk) |
| x86_64 (محاكيات / أجهزة Intel) | `CHIZEN-Food-1.1.0-x86_64.apk` | [تحميل APK](https://github.com/hzgmi/chizen-downloads/releases/download/v1.1.0-food/CHIZEN-Food-1.1.0-x86_64.apk) |

### 💻 ويندوز (Windows 10/11 — 64-bit)

| النوع | الملف | رابط التحميل المباشر |
| --- | --- | --- |
| مثبّت (Setup) | `CHIZEN-Food-Setup-1.1.0.exe` | [تحميل المثبّت](https://github.com/hzgmi/chizen-downloads/releases/download/v1.1.0-food-windows/CHIZEN-Food-Setup-1.1.0.exe) |
| نسخة محمولة (Portable) | `CHIZEN-Food-1.1.0-windows-portable.zip` | [تحميل ZIP](https://github.com/hzgmi/chizen-downloads/releases/download/v1.1.0-food-windows/CHIZEN-Food-1.1.0-windows-portable.zip) |

> **ما هو CHIZEN Food؟** تطبيق منفصل لإدارة توصيل «شيزن فود»: قائمة السواقين (إضافة/تعديل/إيقاف/حذف/بحث + استيراد مندوبي التوصيل الحاليين `delivery_mgr`)، تعيين سواقين توصيل لكل مدينة من مناطق عدن العشر مع مبلغ توصيل خاص لكل سواق في كل مدينة، وتعديل سعر توصيل المدينة للعميل (`foodShippingFee`). **وللمدير العام:** قسم «شيزن فود» لإدارة بنرات الطعام (`config/food_banners`)، المتاجر والمطاعم بأقسامها السبعة (`config/food_restaurants`)، الوجبات والمنتجات لكل متجر (`products`)، وأسعار توصيل شيزن فود لمناطق عدن (`config/pickup_areas`). الدخول بحسابات CHIZEN الحالية: المدير العام (`super_admin`) أو مدير التوصيل (`delivery_mgr`).

> **جديد 1.1.0:** قسم «شيزن فود» (للمدير العام `super_admin` فقط): بنرات طعام حتى 4 مع معاينة حية، المتاجر والمطاعم في 7 أقسام (إضافة/تعديل/حذف/استعادة الافتراضي)، الوجبات والمنتجات لكل متجر مع قوائم افتراضية جاهزة، وأسعار توصيل شيزن فود لمناطق عدن. إضافة إلى كل مزايا السواقين والمدن وتعييناتهم السابقة.

> **إصلاح 1.0.2 (ويندوز):** إصلاح انهيار التطبيق عند حفظ أي تعديل (استبدال معاملات Firestore بـ WriteBatch)، وإصلاح إزالة تعيين السواق من المنطقة أو حذف السواق لتُحفظ بشكل نهائي (كتابة مستند `config/food_delivery` كاملاً بدون merge).

---

## 📦 كل الإصدارات

يمكنك استعراض جميع الإصدارات والملفات من صفحة [Releases](https://github.com/hzgmi/chizen-downloads/releases).

</div>

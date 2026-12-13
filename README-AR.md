# دين ودنيا — SwiftUI

مشروع iPhone أصلي باستخدام SwiftUI، مع واجهة عربية RTL.

## المتطلبات
- Xcode 16 أو أحدث على macOS.
- XcodeGen.
- iOS 17 أو أحدث.

## فتح المشروع
1. ثبّت Xcode من Mac App Store.
2. ثبّت XcodeGen:
   ```bash
   brew install xcodegen
   ```
3. افتح مجلد المشروع في Terminal ثم نفّذ:
   ```bash
   xcodegen generate
   open DeenAndDunya.xcodeproj
   ```
4. اختر Signing & Capabilities ثم اختر فريق التوقيع الخاص بك.
5. شغّل التطبيق على Simulator أو iPhone.

## GitHub
ارفع محتويات هذا المجلد إلى مستودع GitHub جديد. ملف GitHub Actions سيبني التطبيق تلقائيًا على محاكي iOS عند كل push أو تشغيل يدوي.

## استخراج IPA
بناء IPA موقّع يتطلب macOS/Xcode وشهادة/ملف provisioning profile مناسبين. إعداد GitHub Actions الحالي يختبر البناء على Simulator فقط ولا ينتج IPA موقّعًا. بعد إعداد أسرار Apple signing يمكن إضافة خطوة Archive/Export.

## ملاحظات وظيفية
- مواقيت الصلاة تُجلب من AlAdhan باستخدام طريقة أم القرى (method=4).
- عند رفض إذن الموقع يستخدم التطبيق إحداثيات الطائف كخيار احتياطي.
- تذكيرات الصلاة والتمارين تُجدول محليًا لليوم الحالي بعد منح إذن الإشعارات.
- التطبيق نموذج أولي وظيفي يحتاج مراجعة واختبارًا على جهاز حقيقي قبل النشر.

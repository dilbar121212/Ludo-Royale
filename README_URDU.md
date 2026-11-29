# Ludo Royale — Android Starter Project

یہ **ابتدائی Android UI پروجیکٹ** ہے، مکمل آن لائن گیم نہیں۔

## اس ورژن میں کیا کام کرتا ہے؟
- Premium Dark + Gold تھیم
- Welcome / Splash جیسی ابتدائی اسکرین
- Login options کی UI
- Guest کے ذریعے Home Dashboard تک جانا
- Home Dashboard کے Game Mode cards
- پانچ tabs کی بنیادی navigation bar

## ابھی کیا فعال نہیں؟
- Google/Facebook/Phone OTP authentication
- حقیقی Ludo rules، dice validation اور multiplayer server
- Friends، chat، voice/video calls، social feed
- Admin dashboard، notifications اور cloud database

ان فیچرز کے لیے backend، Firebase/LiveKit configuration، سرور اور مکمل testing درکار ہوگی۔ Login buttons ابھی صرف UI ہیں؛ کسی اکاؤنٹ میں سائن اِن نہیں کرتے۔

## موبائل سے اگلا مرحلہ
اس ZIP کو محفوظ رکھیں۔ اسے GitHub repository میں اپ لوڈ کیا جا سکتا ہے، پھر شامل GitHub Actions workflow کلاؤڈ میں Debug APK بنانے کی کوشش کرے گا۔ Build کامیاب ہونے کے بعد APK کو Actions کے Artifacts سے حاصل کیا جا سکتا ہے۔

## Cloud build
1. GitHub پر نئی repository بنائیں۔
2. اس ZIP کے اندر موجود تمام فائلیں repository میں اپ لوڈ کریں۔
3. `.github/workflows/android-build.yml` میں موجود workflow خود چل جائے گا۔
4. GitHub repository کے Actions حصے میں build مکمل ہونے دیں۔
5. کامیاب run کے Artifacts میں `LudoRoyale-debug-apk` ڈاؤن لوڈ کریں۔

نوٹ: GitHub اکاؤنٹ اور repository کی visibility/settings کے مطابق Actions دستیابی اور منٹس کی حدود مختلف ہو سکتی ہیں۔

## Technical details
- Kotlin
- Jetpack Compose
- Material 3
- Navigation bar کا ابتدائی UI
- Package: `com.ludoroyale.app`
- Minimum Android API: 26
- Gradle build: GitHub-hosted build runner کے لیے

## اہم
یہ پروجیکٹ ابھی prototype foundation ہے۔ اسے Play Store پر مکمل گیم کے طور پر شائع نہ کریں۔ پہلے game engine، secure backend، authentication، privacy, moderation اور device testing مکمل کرنا ضروری ہے۔

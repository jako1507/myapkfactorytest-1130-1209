# My APK Factory — Test project

Bu kichik Kotlin + Jetpack Compose Android ilovasi APK Builder sinovi uchun.

## Kutiladigan natija
- Loyiha turi: Native Android (Kotlin + Jetpack Compose)
- Gradle: 8.11.1
- Android Gradle Plugin: 8.9.2
- Java target: 17 (CI runner Java 21 bilan ham ishlashi mumkin)
- Debug build: `assembleDebug`
- Kutiladigan APK: `app/build/outputs/apk/debug/app-debug.apk`

Ilovada oddiy hisoblagich, “Oshirish” va “Qayta boshlash” tugmalari bor.

Eslatma: bu ZIP ichida Gradle Wrapper JAR va `gradlew` skriptlari yo‘q. Builder `gradle-wrapper.properties` dagi versiyani o‘qib Gradle’ni o‘rnatishi yoki o‘zining Gradle fallback mexanizmidan foydalanishi kerak.

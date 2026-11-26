# Tolqin va tovush – APK

## A) Kompyutersiz (GitHub orqali, bepul)
1. github.com da akkaunt oching, yangi repository yarating.
2. Shu papkadagi BARCHA fayllarni (.github papkasi bilan) repository ga yuklang.
3. "Actions" bo‘limiga o‘ting -> "Build APK" ishga tushishini kuting (~5 daqiqa).
4. Tugagach, ishga tushirishni oching -> pastdagi "Artifacts" dan tolqin-tovush-apk ni yuklab oling (zip ichida app-debug.apk).
5. APK ni telefonga o‘tkazib o‘rnating ("noma’lum manbalardan o‘rnatish" ruxsati kerak).

## B) Kompyuterda
Kerak: Node.js 20, Java 17, Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android   # Android Studio: Build > Build APK(s)

## Kontentni o‘zgartirish
www/index.html faylini tahrirlang va qayta yuklang.

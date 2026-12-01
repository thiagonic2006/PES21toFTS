# PES 2021 -> FTS 15 kit converter (Android, arm64-v8a)
1. Instalá Android Studio (Ladybug o más nuevo) y abrí esta carpeta.
2. Build > Build Bundle(s) / APK(s) > Build APK(s)  (o `gradle assembleDebug`).
3. El APK queda en app/build/outputs/apk/debug/. Es 64 bits (arm64-v8a).
convert.py = el mismo algoritmo en Python (PIL + scipy) para probar rápido en PC.
Si una pieza sale girada, editá su rotación en KitConverter.kt (lista `slots`) o en MAP de convert.py.

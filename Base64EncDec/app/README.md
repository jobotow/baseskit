# bases kit (native Kotlin)

Formats: Base16, Base32, Base45, Base58, Base62, Base64, Base85 (Ascii85).

Open this folder in Android Studio (Koala or newer), let Gradle sync, then Run.
Android Studio creates the Gradle wrapper jar/scripts automatically on first sync.

- Kotlin + Jetpack Compose (Material 3), no WebView
- minSdk 21, targetSdk 34, package com.jobotow.base64
- UTF-8 safe (emoji/accents), URL-safe option, clear error on invalid input
- Logic lives in Codecs.kt and Base64Codec.kt, UI in MainActivity.kt

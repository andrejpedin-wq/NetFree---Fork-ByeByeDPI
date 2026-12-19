# NetFree for Android

**NetFree** — форк открытого приложения [ByeByeDPI for Android](https://github.com/romanvht/ByeByeDPI) (версия 1.8.2), распространяемый под лицензией GPL-3.0. Как и оригинал, приложение локально запускает ByeDPI и перенаправляет трафик через него, используя VPN-режим Android; ничего не отправляется на удалённые серверы.

[English version](README-en.md)

**Скачать APK:** [Releases → 1.4.4](https://github.com/andrejpedin-wq/NetFree---Fork-ByeByeDPI/releases) (Android 5.0+, `armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64`).

## Что изменено относительно ByeByeDPI 1.8.2

- Название приложения — **NetFree**, собственный package id `com.buddyapps.netfree`, своя иконка.
- **Новый главный экран:** градиентная «герой»-подложка, круглая кнопка питания 160 dp с декоративным кольцом, крупный статус и адрес прокси, чип текущей стратегии, плитки-кнопки 2×2 (Редактор, Настройки, Подбор, Списки) со скруглением 20 dp и тонкой обводкой.
- **Изумрудная палитра** (teal / emerald) для светлой и тёмной тем, в том числе на Android 12+ с Material You: добавлен `ThemeOverlay.NetFree`, динамические цвета отключены (`isMaterial3DynamicColorApplied = false`), цвета заданы явно.
- **Анимации:**
  - нажатие на кнопку питания — карточка пульсирует (масштаб 1.0 → 0.92, 110 мс, туда-обратно), иконка поворачивается на 360° (650 мс);
  - подключено — карточка плавно «дышит» (масштаб 1.0 ↔ 1.035, 1400 мс, бесконечно, AccelerateDecelerate);
  - отключено — короткий «оседающий» импульс (1.0 → 0.94, 160 мс, туда-обратно).
- Обновлены карточки списков и результатов теста (скругление 20 dp, тонкая обводка, аккуратные цвета текста).
- Тексты интерфейса: упоминания ByeByeDPI заменены на NetFree / «Обход DPI».

Логика работы VPN, стратегий и тестов не менялась. Нативные компоненты — [byedpi](https://github.com/hufrea/byedpi) и [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) — включены в репозиторий как исходники (зафиксированы на upstream-ревизиях ByeByeDPI v.1.8.2) и собираются NDK при сборке.

## Структура

```
app/src/main/
├── java/io/github/romanvht/byedpi/   # Kotlin-исходники (логика, MainActivity с анимациями)
├── cpp/byedpi/                       # исходники hufrea/byedpi (v.1.8.2)
├── jni/hev-socks5-tunnel/            # исходники heiher/hev-socks5-tunnel (v.1.8.2)
└── res/                              # ресурсы: layouts, drawable, mipmap, themes, strings
```

## Схема сборки (нативные компоненты)

Схема соответствует upstream ByeByeDPI v.1.8.2 и специально не менялась:

- `app/src/main/cpp/` — **CMake** собирает `libbyedpi` из vendored `byedpi` (`externalNativeBuild` в `app/build.gradle.kts`, точка входа `app/src/main/cpp/CMakeLists.txt`).
- `app/src/main/jni/hev-socks5-tunnel/` — **ndk-build** собирает `libhev-socks5-tunnel` (задача `runNdkBuild` в `app/build.gradle.kts`, `APP_BUILD_SCRIPT=src/main/jni/Android.mk`, `NDK_APPLICATION_MK=src/main/jni/Application.mk`). Внутри vendored зависимости: `src/core` (hev-socks5-core), `third-part/{hev-task-system,lwip,yaml}`.
- `jni/Application.mk` содержит `APP_CFLAGS` с `PKGNAME=io/github/romanvht/byedpi/core` (как в upstream) — это ожидаемо и не требует отдельного каталога `jni/byedpi`.

## Сборка через Gradle

Требования:

- JDK 17;
- Android SDK Platform 36 и Build-Tools 36.0.0;
- NDK (side by side) и CMake 3.22.1 — проще всего установить через Android Studio (SDK Manager → SDK Tools) или `sdkmanager`.

```bash
# 1. Клонировать репозиторий (нативные исходники уже внутри)
git clone https://github.com/andrejpedin-wq/NetFree---Fork-ByeByeDPI.git
cd NetFree---Fork-ByeByeDPI

# 2. Создать local.properties с путём к Android SDK (или задать ANDROID_HOME)
echo "sdk.dir=/path/to/Android/Sdk" > local.properties

# 3. Собрать
./gradlew assembleDebug      # отладочный APK
./gradlew assembleRelease    # релизный APK (нужна подпись)
```

Готовые APK появятся в `app/build/outputs/apk/debug/` и `app/build/outputs/apk/release/`.

> Проверено не полностью: на машине автора сборка уверенно проходит Kotlin/dex-стадию, а нативная часть (byedpi + hev-socks5-tunnel через NDK/CMake) требует обычного x86_64 Linux/macOS/Windows с Android Studio или CI — в Termux/на Alpine CMake-бинарники SDK не запускаются.

### Подпись релиза

Добавьте в `app/build.gradle.kts` внутри `android { }`:

```kotlin
signingConfigs {
    create("release") {
        storeFile = file(System.getenv("KEYSTORE_PATH") ?: "release.jks")
        storePassword = System.getenv("KEYSTORE_PASSWORD") ?: ""
        keyAlias = System.getenv("KEY_ALIAS") ?: "release"
        keyPassword = System.getenv("KEY_PASSWORD") ?: ""
    }
}
buildTypes {
    getByName("release") {
        signingConfig = signingConfigs.getByName("release")
    }
}
```

и запустите `KEYSTORE_PATH=... KEYSTORE_PASSWORD=... KEY_ALIAS=... KEY_PASSWORD=... ./gradlew assembleRelease`.

## Лицензия

GPL-3.0 — см. [LICENSE](LICENSE). Исходный код основан на ByeByeDPI for Android © romanvht и участниках проекта; нативные компоненты распространяются под своими лицензиями (byedpi — MIT, hev-socks5-tunnel — GPL-3.0).

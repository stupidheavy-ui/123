# BoxBearingPressApp

Проект Android (Kotlin + Jetpack Compose) — калькулятор натяга подшипника (букса).

## Как собрать .apk (локально)
1. Установите Android Studio (Arctic Fox или новее) и SDK с Android 34.
2. Откройте эту папку (`File → Open`) в Android Studio.
3. Дождитесь синхронизации Gradle.
4. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. После сборки Android Studio покажет ссылку на `app-debug.apk` — скачайте и установите на телефон.

## Почему я не прислал .apk сразу
На этом сервисе нет установленного Android SDK и инструментов сборки (Gradle/Java/Android build tools). Поэтому я не могу собрать .apk прямо здесь. Зато приложил полный исходник — ты можешь собрать у себя или на CI (см. ниже).

## Быстрая сборка в облаке (GitHub Actions)
Если хочешь, могу добавить готовый `.github/workflows/android.yml`, который будет автоматически собирать APK при push в репозиторий и выкладывать артефакты. Скажи — сгенерирую YAML для GitHub Actions.


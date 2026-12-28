# Калькулятор (Material 3 Expressive · Монохром)

Простенький калькулятор для 8–9 класса с дизайном Material 3 Expressive.

## Что есть
- **Режим «Простой»** — базовые действия `+ − × ÷`, скобки, процент `%`, `C`, `CE`, `=`.
- **Режим «Инструмент»** — школьные функции: `sin`/`cos`/`tan` (градусы), `√`, `log`, `ln`, `abs`, `fact` (`!`), степени.
- **Настройки** — выбор цвета дизайна (6 оттенков), переключатель монохромного режима, выбор режима калькулятора.
- Настройки сохраняются (Android: DataStore; веб: localStorage).

## Файлы проекта (Android)
```
CalculatorApp/
├── build.gradle
├── settings.gradle
├── gradle/wrapper/gradle-wrapper.properties
└── app/
    ├── build.gradle
    ├── src/main/AndroidManifest.xml
    ├── src/main/res/values/{colors,strings,themes}.xml
    └── src/main/java/com/antigem/calculator/
        ├── MainActivity.kt
        ├── CalculatorViewModel.kt
        ├── CalculatorEngine.kt
        ├── theme/Theme.kt
        ├── screens/{CalculatorScreen,SettingsScreen}.kt
        └── components/Keypad.kt
```

## Сборка Android-приложения
Открой папку `CalculatorApp` в **Android Studio** (Файл → Открыть) и соберите APK/АAB:
- meny Build → Build Bundle(s) / APK(s) → Build APK(s)

Требуется: Android SDK, Gradle (в этой среде их нет, поэтому APK собрать напрямую не удалось — см. веб-версию ниже).

## Сразу работает — веб-версия
Открой файл `CalculatorApp/calculator.html` в любом браузере на телефоне или компьютере. Дизайн, режимы и настройки идентичны Android-версии.

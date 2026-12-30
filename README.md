# Mobile Harness AI

Модификация [Mobile Harness 1.0.11](https://github.com/techjarves/Mobile-Harness) для Android 9 и новее, ARM64. Устанавливается рядом с оригиналом под именем пакета `com.jarves.mh.ai`. Сборка подписана отдельно от оригинала.

- [Скачать APK](https://github.com/maksimsoklubut-lang/Axion_Ai/raw/refs/heads/mobile-harness-ai/Mobile-Harness-AI.apk)
- [Исходники и инструкция BUILD-AI.md](Mobile-Harness-AI-source.zip)
- [Контрольные суммы SHA-256](SHA256.txt)

В разделе «ИИ-агент» выберите Claude Code или DeepSeek Harness, затем Google AI Studio. Введите ключ Gemini и выберите доступную модель. Для нескольких ключей одного провайдера откройте «Учётные данные» и нажмите «+ Добавить ключ». Чтобы активировать ключ, нажмите на него в списке. Действуют квоты провайдера.

Это онлайн-сборка. При настройке среда разработки скачивается отдельно. Проверены подпись и три модульных теста. Проверка на телефоне с действующим ключом Gemini не проводилась.

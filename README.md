Делаю программы, которые экономят время. Сейчас работаю над **Clarity** — приложением для тех, кто монтирует видео из записей стримов.

[![Clarity — из стрима в клипы](./clarity.png)](https://github.com/miraclegodxz/Clarity-V1)

**[Скачать для Windows x64](https://github.com/miraclegodxz/Clarity-V1/releases/latest/download/Clarity-Setup.exe)** · [Репозиторий](https://github.com/miraclegodxz/Clarity-V1) · [Все версии](https://github.com/miraclegodxz/Clarity-V1/releases) · [Оставить отзыв](https://github.com/miraclegodxz/Clarity-V1/issues/new)

## Что умеет Clarity

Я сделал Clarity, чтобы не приходилось пересматривать весь стрим в поисках нескольких удачных моментов. Приложение находит эпизоды, подгоняет кадр под вертикальное видео и добавляет субтитры. Перед экспортом можно поправить границы клипа или собрать несколько эпизодов в один длинный ролик.

Clarity бесплатна. Без API-ключа она выбирает моменты по речи, звуку и активности чата. Если подключить внешнюю модель ИИ, можно искать по описанию, например «найди все неожиданные победы». Запросы к модели оплачиваются по тарифу выбранного сервиса.

## Технологии Clarity

**Интерфейс** · TypeScript · React · C# · WebView2  
**Обработка видео и речи** · Python · FFmpeg · OpenCV · faster-whisper

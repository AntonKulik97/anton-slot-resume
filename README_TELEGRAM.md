# Anton Slot Resume — Telegram Mini App / GitHub Pages

## Что внутри

- `index.html` — интерактивное резюме-игра.
- `assets/` — фото Антона.
- `official_resume_anton_kulik.pdf` — официальное PDF-резюме, которое скачивается по кнопке «Получить резюме».

## Как обновить на GitHub Pages

1. Открой репозиторий `anton-slot-resume`.
2. Нажми `Add file` → `Upload files`.
3. Загрузи содержимое этой папки:
   - `index.html`
   - папку `assets`
   - `official_resume_anton_kulik.pdf`
   - `README_TELEGRAM.md`
4. Нажми `Commit changes`.
5. Подожди 1-3 минуты, пока GitHub Pages обновит сайт.

Если папка `assets` снова не загрузится целиком, можно загрузить файлы `anton.jpg` и `anton.webp` в корень репозитория. В коде есть fallback: если `assets/anton.webp` не найден, сайт попробует открыть `anton.webp` из корня.

## Как работает кнопка PDF

В `index.html` кнопка «Получить резюме» ведёт на файл:

```html
<a href="official_resume_anton_kulik.pdf" download>Получить резюме</a>
```

Поэтому файл PDF должен лежать рядом с `index.html` в корне сайта.

## Telegram Mini App

Telegram Mini App открывает обычный HTTPS-сайт внутри Telegram.
После публикации на GitHub Pages используй ссылку вида:

```text
https://AntonKulik97.github.io/anton-slot-resume/
```

Дальше в BotFather:

1. `/mybots`
2. выбрать бота
3. `Bot Settings` → `Menu Button`
4. добавить ссылку на сайт


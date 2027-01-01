<div align="center">

# NEFTG

**Сайт Telegram-канала про Нефтеюганск — «Наш город. Наш юмор»**

![Status](https://img.shields.io/badge/status-archived-B82C2C?style=for-the-badge)
![Stack](https://img.shields.io/badge/HTML%20%2F%20CSS%20%2F%20JS-vanilla-1E1E1E?style=for-the-badge)
![Design](https://img.shields.io/badge/design-Figma-302A2A?style=for-the-badge&logo=figma&logoColor=white)
![Backend](https://img.shields.io/badge/backend%20prototype-Flask%20%2B%20PostgreSQL-1E1E1E?style=for-the-badge&logo=python&logoColor=white)

</div>

> [!IMPORTANT]
> **Проект закрыт и переведён в архив.**
> Репозиторий сохранён исключительно для истории как одна из первых работ. Поддержка и доработка не планируются. Бывший домен `neftg.ru` больше не поддерживается в рамках этого проекта.

## О проекте

Изначально `NEFTG` делался **буквально руками спустя около месяца после начала изучения вёрстки** — на чистой статике (HTML, CSS, немного vanilla JS), без фреймворков и сборщиков. Весь дизайн страниц и концепты мерча были собраны самостоятельно в Figma, а сам сайт доведён до деплоя на хостинг.

Позже, в начале 2026 года, в репозиторий добавили прототип бэкенда на Flask, PostgreSQL и Telegram-боте (`pyTelegramBotAPI`), чтобы автоматически подтягивать посты, медиа и реакции канала на страницу «Активность». В таком состоянии проект и зафиксирован в архиве.

## Что внутри

- **Страницы:**
  - `index.html` — главная с баннером города, анимированным счётчиком подписчиков (`tg.i-c-a.su` / `telegram-widget.vercel.app` + fallback) и описанием проекта.
  - `activity.html` — «Мем месяца», пьедестал лидеров, всплывающая справка и лента постов из БД (через Jinja2).
  - `Merch.html` — витрина концептов мерча (`NF Black`, `NC Black`, `NC pickmi`) с zoom-эффектом и подменой фото по hover.
  - `paschalko.html` — пасхалка под кнопкой Instagram.
- **Фронтенд-детали:** адаптивный CSS-only бургер на checkbox, фиксированный header с уменьшением при скролле, локальные шрифты `Unbounded` и `Archivo Black` (часть шрифтов из макета расходилась между десктопными и мобильными браузерами).
- **Бэкенд-прототип (`back/`):**
  - `back/app.py` — Flask-сервер, отдаёт шаблоны и статику из `/styles`, читает посты/реакции/медиа из PostgreSQL и кэширует ссылки на файлы Telegram (`lru_cache` + сброс по таймеру каждые 50 минут).
  - `back/main.py` — Telegram-бот (`pyTelegramBotAPI`) для инициализации таблиц (`posts`, `reactions`, `post_media`), импорта пересланных постов/альбомов от админов и команды `/clear`.

## Дизайн в Figma

<p align="center">
  <strong>Макеты страниц (десктоп, мобайл, попап, мерч)</strong><br>
  <img src="for_readme/image.png" alt="Макеты страниц NEFTG в Figma" width="100%">
</p>

<p align="center">
  <strong>Концепты мерча</strong><br>
  <img src="for_readme/image%20copy.png" alt="Концепты мерча NEFTG в Figma" width="100%">
</p>

## Скриншоты готового сайта

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Главная (<code>index.html</code>)</strong><br><br>
      <img src="for_readme/image%20copy%202.png" alt="Главная страница NEFTG" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>Мерч (<code>Merch.html</code>)</strong><br><br>
      <img src="for_readme/image%20copy%204.png" alt="Страница мерча NEFTG" width="100%">
    </td>
  </tr>
</table>

<p align="center">
  <strong>Активность (<code>activity.html</code>)</strong><br><br>
  <img src="for_readme/image%20copy%203.png" alt="Страница активности NEFTG" width="420">
</p>

## Структура репозитория

```text
NEFTG-RES/
├── index.html              # Главная страница
├── activity.html           # Активность и лента постов (Jinja2)
├── Merch.html              # Витрина концептов мерча
├── paschalko.html          # Пасхалка по ссылке Instagram
├── styles/
│   ├── index.css           # Общие стили, header/footer, адаптив
│   ├── activity.css        # Стили страницы «Активность»
│   ├── Merch.css           # Стили страницы «Мерч»
│   ├── paschalko.css       # Стили страницы-пасхалки
│   ├── img/                # Графика, фото города, иконки, мокапы
│   └── script/
│       └── index.js        # Скролл хедера и счётчик подписчиков
├── fonts/
│   ├── ArchivoBlack-Regular.ttf
│   └── Unbounded-Regular.ttf
├── back/
│   ├── app.py              # Flask-приложение
│   └── main.py             # Telegram-бот для сбора постов в PostgreSQL
├── for_readme/             # Исходники макетов и скриншоты для README
└── .gitignore
```

## Стек

| Слой | Технологии |
| :--- | :--- |
| Вёрстка и логика | HTML5, CSS3, JavaScript (ES6+) |
| Дизайн и мерч | Figma |
| Типографика | `Archivo Black`, `Unbounded` |
| Бэкенд-прототип (`back/`) | Python, Flask, `psycopg2`, `requests`, `pyTelegramBotAPI`, `python-dotenv`, PostgreSQL |

## Хронология

| Дата | Этап |
| :--- | :--- |
| `2025-12-12` | Первый релиз (`v1.0`): чистая статика по макетам Figma, 4 страницы, адаптив, счётчик подписчиков |
| `2025-12-15` | Добавлены макеты и скриншоты в `for_readme/` |
| `2026-01-16` | Добавлен Telegram-бот для сбора постов |
| `2026-02-02` — `2026-02-19` | Интеграция Flask + PostgreSQL + Jinja2-шаблонов, перенос статики в `styles/` |
| `2026-03-11` | Вынос настроек БД и токена бота в `.env`, удаление `.vs/` из индекса Git |
| Архив | Финальное оформление `README.md`, архивный релиз и перевод репозитория в read-only |

## Примечание по запуску

Репозиторий хранится «как есть», без `requirements.txt`, `Dockerfile` и `.env.example`:

- После интеграции с Flask в HTML-файлах остались Jinja2-конструкции (`url_for`, `{% for %}`), поэтому для корректного отображения ленты и подключения скрипта страницы рассчитаны на раздачу через `back/app.py`, а не простое открытие файлом в браузере.
- Для запуска `back/app.py` и `back/main.py` использовались PostgreSQL (`localhost:5432`) и переменные окружения `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `BOT_TOKEN` в `.env`.

---

<div align="center">
<sub>Архивная работа PLTNGM · оставлено без рефакторинга как точка отсчёта</sub>
</div>

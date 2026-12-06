<div align="center">
  <img src="https://raw.githubusercontent.com/momo-framework/design-assets/main/png/mark/momo-mark-480.png" height="144px" alt="Momo">
  <h1>
    Momo
  </h1>
</div>

<div align="center">

  <img src="https://img.shields.io/badge/Vue-3.5-42B883?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3.5"/>
  <img src="https://img.shields.io/badge/Nuxt-4-00DC82?style=flat-square&logo=nuxt&logoColor=white" alt="Nuxt 4"/>
  <img src="https://img.shields.io/badge/PHP-8.5-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.5"/>
  <a href="https://anidzen.com">
    <img src="https://img.shields.io/badge/website-anidzen.com-blue?style=flat-square" alt="anidzen.com"/>
  </a>
  <a href="https://vahe-sargsyan.com">
    <img src="https://img.shields.io/badge/author-vahe--sargsyan.com-blue?style=flat-square" alt="vahe-sargsyan.com"/>
  </a>
  <img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey?style=flat-square" alt="License"/>

</div>

<div align="center">
  <b>PHP 8.5-фреймворк для модульных монолитов на Swoole.</b><br/>
  Приложение из модулей с проверяемыми границами, где база, кеш, очередь, логи, файлы и уведомления есть всегда.
</div>

<div align="center">
  <a href="https://github.com/momo-framework/.github/blob/main/profile/README.md">🇬🇧 English</a> · 🇷🇺 Русский · <a href="https://github.com/momo-framework/.github/blob/main/profile/README.hy.md">🇦🇲 Հայերեն</a>
</div>

---

Momo отдаёт HTTP и JSON из долгоживущих воркеров Swoole. В нём нет шаблонов, браузерных сессий и ассетов: экраны собираются на Momo UI в своём репозитории.

- PostgreSQL или MySQL, Redis, RabbitMQ для очереди, ClickHouse для логов, S3 для файлов, одинаково в каждом приложении
- Контейнер, маршруты и конфиг компилируются в PHP-файлы при сборке, без рефлексии внутри запроса
- PHPStan level 10 и `declare(strict_types=1)` в каждом пакете

Первым выкладывается кит, PHP-пакеты следом.

## Momo UI

- [ui](https://github.com/momo-framework/ui), `@momo-framework/ui`: Vue-компоненты для таблиц, форм, окон и каркаса приложения, со стилями из токенов или без стилей через pass-through
- [ui-themes](https://github.com/momo-framework/ui-themes), `@momo-framework/themes`: двадцать три языка дизайна как пресеты токенов, светлая и тёмная схема
- [ui-motion](https://github.com/momo-framework/ui-motion), `@momo-framework/motion`: больше сорока пресетов анимации на GSAP, плавная прокрутка на Lenis
- [ui-nuxt](https://github.com/momo-framework/ui-nuxt), `@momo-framework/nuxt`: токены в серверном HTML, автоимпорт компонентов, цветовая схема из cookie
- [ui-docs](https://github.com/momo-framework/ui-docs): рабочий экран CRM, основы каждого пресета и все компоненты

## Расширения

Живут отдельно от кита: приложение, которому они не нужны, их не грузит.

- [ui-charts](https://github.com/momo-framework/ui-charts), `@momo-framework/charts`: графики на ECharts, нарисованные токенами кита
- [ui-maps](https://github.com/momo-framework/ui-maps), `@momo-framework/maps`: карты на MapLibre GL со своим файлом PMTiles, без ключей и сервиса тайлов
- [ui-media](https://github.com/momo-framework/ui-media), `@momo-framework/media`: поле картинки с редактором: кадр, масштаб, поворот, отражение
- [ui-phone](https://github.com/momo-framework/ui-phone), `@momo-framework/phone`: номер телефона со страной, хранится в E.164

## Фреймворк Momo

Ядро, HTTP на Swoole, маршруты, ORM, очередь, кеш, модули и установщик `momo new`. Пакеты пока не открыты.

## Дизайн

- [design-assets](https://github.com/momo-framework/design-assets): коровка Momo, её цвета, SVG и PNG

## Вклад

У Momo один автор. Pull request и соавторство не принимаются. Ошибка идёт в issues своего репозитория.

## Лицензия

[AGPL-3.0-or-later](https://github.com/momo-framework/.github/blob/main/LICENSE).

---

<div align="center">
  <sub>© 2024 - 2026 Anidzen Labs. Innovation through simplicity.</sub><br/>
  <sub>Built by <a href="https://anidzen.com">anidzen.com</a> and <a href="https://vahe-sargsyan.com/">w33bvGL</a></sub>
</div>

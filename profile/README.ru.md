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
  <img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey?style=flat-square" alt="License"/>

</div>

<div align="center">
  <b>Vue- и Nuxt-кит для экранов CRM и PHP-фреймворк под ними.</b><br/>
  Таблицы, формы и окна с клавиатурой и ARIA, двадцать три языка дизайна в токенах, API на PHP 8.5 и Swoole.
</div>

<div align="center">
  <a href="https://github.com/momo-framework/.github/blob/main/profile/README.md">🇬🇧 English</a> · 🇷🇺 Русский · <a href="https://github.com/momo-framework/.github/blob/main/profile/README.hy.md">🇦🇲 Հայերեն</a>
</div>

---

На Momo Anidzen Labs строит свои продукты, среди них CRM для клиник. Каждый экран и каждый эндпоинт этих продуктов собран из пакетов ниже.

## Momo UI

- [ui](https://github.com/momo-framework/ui), `@anidzen/momo-ui`: Vue-компоненты для таблиц, форм, окон и каркаса приложения, со стилями из токенов или без стилей через pass-through
- [ui-themes](https://github.com/momo-framework/ui-themes), `@anidzen/momo-themes`: двадцать три языка дизайна как пресеты токенов, светлая и тёмная схема
- [ui-motion](https://github.com/momo-framework/ui-motion), `@anidzen/momo-motion`: больше сорока пресетов анимации на GSAP, плавная прокрутка на Lenis
- [ui-nuxt](https://github.com/momo-framework/ui-nuxt), `@anidzen/momo-nuxt`: токены в серверном HTML, автоимпорт компонентов, цветовая схема из cookie
- [ui-docs](https://github.com/momo-framework/ui-docs): рабочий экран CRM, основы каждого пресета и все компоненты

## Расширения

Живут отдельно от кита: приложение, которому они не нужны, их не грузит.

- [ui-charts](https://github.com/momo-framework/ui-charts), `@anidzen/momo-charts`: графики на ECharts, нарисованные токенами кита
- [ui-maps](https://github.com/momo-framework/ui-maps), `@anidzen/momo-maps`: карты на MapLibre GL со своим файлом PMTiles, без ключей и сервиса тайлов
- [ui-media](https://github.com/momo-framework/ui-media), `@anidzen/momo-media`: поле картинки с редактором: кадр, масштаб, поворот, отражение
- [ui-phone](https://github.com/momo-framework/ui-phone), `@anidzen/momo-phone`: номер телефона со страной, хранится в E.164

## Фреймворк Momo

Модульный монолит на PHP 8.5 и Swoole: модули с проверяемыми границами, база, кеш, очередь, логи, файлы и уведомления в каждом приложении. Его пакеты переедут сюда после кита.

## Вклад

У Momo один автор. Pull request и соавторство не принимаются. Ошибка идёт в issues своего репозитория.

## Лицензия

[AGPL-3.0-or-later](https://github.com/momo-framework/.github/blob/main/LICENSE).

---

<div align="center">
  <sub>© 2024 - 2026 Anidzen Labs. Innovation through simplicity.</sub><br/>
  <sub>Built by <a href="https://anidzen.com">anidzen.com</a> and <a href="https://vahe-sargsyan.com/">w33bvGL</a></sub>
</div>

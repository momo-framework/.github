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
  <b>A PHP 8.5 framework for modular monoliths on Swoole.</b><br/>
  An app of modules with checked boundaries, where the database, cache, queue, logs, files and notifications are always there.
</div>

<div align="center">
  🇬🇧 English · <a href="https://github.com/momo-framework/.github/blob/main/profile/README.ru.md">🇷🇺 Русский</a> · <a href="https://github.com/momo-framework/.github/blob/main/profile/README.hy.md">🇦🇲 Հայերեն</a>
</div>

---

Momo serves HTTP and JSON from long-running Swoole workers. It has no templates, browser sessions or assets: the screens are built on Momo UI in their own repo.

- PostgreSQL or MySQL, Redis, RabbitMQ for the queue, ClickHouse for logs, S3 for files, the same in every app
- Container, routes and config compiled to PHP files at build time, no reflection inside a request
- PHPStan level 10 and `declare(strict_types=1)` in every package

The kit is published first, the PHP packages follow.

## Momo UI

- [ui](https://github.com/momo-framework/ui), `@momo-framework/ui`: Vue components for tables, forms, dialogs and the app frame, styled by tokens or unstyled with pass-through
- [ui-themes](https://github.com/momo-framework/ui-themes), `@momo-framework/themes`: twenty three design languages as presets of tokens, light and dark
- [ui-motion](https://github.com/momo-framework/ui-motion), `@momo-framework/motion`: more than forty motion presets on GSAP, smooth scroll on Lenis
- [ui-nuxt](https://github.com/momo-framework/ui-nuxt), `@momo-framework/nuxt`: tokens in the server HTML, auto-imported components, the colour scheme from a cookie
- [ui-docs](https://github.com/momo-framework/ui-docs): a working CRM screen, the foundations of each preset and every component

## Extensions

They live apart from the kit, so an app that does not need them does not load them.

- [ui-charts](https://github.com/momo-framework/ui-charts), `@momo-framework/charts`: charts on ECharts drawn from the tokens of the kit
- [ui-maps](https://github.com/momo-framework/ui-maps), `@momo-framework/maps`: maps on MapLibre GL with your own PMTiles file, no keys and no tile service
- [ui-media](https://github.com/momo-framework/ui-media), `@momo-framework/media`: an image field with an editor for crop, zoom, rotation and flip
- [ui-phone](https://github.com/momo-framework/ui-phone), `@momo-framework/phone`: a phone number with a country, stored as E.164

## Momo framework

Kernel, HTTP on Swoole, routing, ORM, queue, cache, modules and the installer `momo new`. The packages are not public yet.

## Design

- [design-assets](https://github.com/momo-framework/design-assets): the cow of Momo, its colours, SVG and PNG

## Contributing

Momo has one author. Pull requests and co-authorship are not accepted. A bug goes to the issues of its repo.

## License

[AGPL-3.0-or-later](https://github.com/momo-framework/.github/blob/main/LICENSE).

---

<div align="center">
  <sub>© 2024 - 2026 Anidzen Labs. Innovation through simplicity.</sub><br/>
  <sub>Built by <a href="https://anidzen.com">anidzen.com</a> and <a href="https://vahe-sargsyan.com/">w33bvGL</a></sub>
</div>

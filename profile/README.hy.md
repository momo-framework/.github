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
  <b>PHP 8.5 ֆրեյմվորք մոդուլային մոնոլիտների համար Swoole-ի վրա։</b><br/>
  Հավելված ստուգվող սահմաններով մոդուլներից, որտեղ բազան, քեշը, հերթը, լոգերը, ֆայլերը և ծանուցումները միշտ կան։
</div>

<div align="center">
  <a href="https://github.com/momo-framework/.github/blob/main/profile/README.md">🇬🇧 English</a> · <a href="https://github.com/momo-framework/.github/blob/main/profile/README.ru.md">🇷🇺 Русский</a> · 🇦🇲 Հայերեն
</div>

---

Momo-ն տալիս է HTTP և JSON Swoole-ի երկարակյաց worker-ներից։ Նրանում չկան շաբլոններ, բրաուզերային սեսիաներ և ասեթներ․ էկրանները կառուցվում են Momo UI-ով իրենց ռեպոզիտորիայում։

- PostgreSQL կամ MySQL, Redis, RabbitMQ հերթի համար, ClickHouse լոգերի համար, S3 ֆայլերի համար, նույնը յուրաքանչյուր հավելվածում
- Կոնտեյները, երթուղիները և կոնֆիգը կոմպիլյացվում են PHP ֆայլերի build-ի ժամանակ, առանց ռեֆլեքսիայի հարցման ներսում
- PHPStan level 10 և `declare(strict_types=1)` յուրաքանչյուր փաթեթում

Առաջինը հրապարակվում է հավաքածուն, PHP փաթեթները՝ հետո։

## Momo UI

- [ui](https://github.com/momo-framework/ui), `@momo-framework/ui`: Vue կոմպոնենտներ աղյուսակների, ձևերի, պատուհանների և հավելվածի կմախքի համար, թոքեններով ոճավորված կամ առանց ոճի՝ pass-through-ով
- [ui-themes](https://github.com/momo-framework/ui-themes), `@momo-framework/themes`: դիզայնի քսաներեք լեզու՝ որպես թոքենների պրեսեթներ, լուսավոր և մուգ
- [ui-motion](https://github.com/momo-framework/ui-motion), `@momo-framework/motion`: շարժման քառասունից ավելի պրեսեթ GSAP-ի վրա, սահուն ոլորում Lenis-ի վրա
- [ui-nuxt](https://github.com/momo-framework/ui-nuxt), `@momo-framework/nuxt`: թոքենները սերվերային HTML-ում, կոմպոնենտների ավտոներմուծում, գունային սխեման cookie-ից
- [ui-docs](https://github.com/momo-framework/ui-docs): աշխատող CRM էկրան, յուրաքանչյուր պրեսեթի հիմքերը և բոլոր կոմպոնենտները

## Ընդլայնումներ

Դրանք ապրում են հավաքածուից առանձին, և հավելվածը, որին դրանք պետք չեն, դրանք չի բեռնում։

- [ui-charts](https://github.com/momo-framework/ui-charts), `@momo-framework/charts`: գրաֆիկներ ECharts-ի վրա՝ հավաքածուի թոքեններով
- [ui-maps](https://github.com/momo-framework/ui-maps), `@momo-framework/maps`: քարտեզներ MapLibre GL-ի վրա՝ սեփական PMTiles ֆայլով, առանց բանալիների և տայլերի ծառայության
- [ui-media](https://github.com/momo-framework/ui-media), `@momo-framework/media`: նկարի դաշտ խմբագրիչով՝ կադր, մասշտաբ, պտույտ, արտացոլում
- [ui-phone](https://github.com/momo-framework/ui-phone), `@momo-framework/phone`: հեռախոսահամար երկրով, պահվում է E.164 ձևաչափով

## Momo ֆրեյմվորք

Միջուկ, HTTP Swoole-ի վրա, երթուղիներ, ORM, հերթ, քեշ, մոդուլներ և `momo new` տեղադրիչը։ Փաթեթները դեռ բաց չեն։

## Դիզայն

- [design-assets](https://github.com/momo-framework/design-assets): Momo-ի կովը, նրա գույները, SVG և PNG

## Ներդրում

Momo-ն ունի մեկ հեղինակ։ Pull request-ներ և համահեղինակություն չեն ընդունվում։ Սխալը գնում է իր ռեպոզիտորիայի issues։

## Լիցենզիա

[AGPL-3.0-or-later](https://github.com/momo-framework/.github/blob/main/LICENSE).

---

<div align="center">
  <sub>© 2024 - 2026 Anidzen Labs. Innovation through simplicity.</sub><br/>
  <sub>Built by <a href="https://anidzen.com">anidzen.com</a> and <a href="https://vahe-sargsyan.com/">w33bvGL</a></sub>
</div>

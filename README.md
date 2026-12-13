# Hi, I'm Tim 👋

Full-stack developer with ~4 years of production experience, mostly **Laravel** and **Nuxt**.

I lead development of an internal B2B CRM: designing architecture, implementing
complex business logic, reviewing code and mentoring junior developers and interns.
I like owning products end-to-end, from the data model to deployment and support
in production.

### Stack

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxtdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Currently exploring:** AI in business applications — an MCP server with OAuth
that lets admins run an event platform from Claude, and Claude code review in CI.

**Side projects:**
- [barzhahub.ru](https://barzhahub.ru) — ticketing & event platform for a city lecture series:
  Laravel API, Telegram and MAX mini apps on Nuxt (on the module below), an admin panel,
  YooKassa payments and web push

### Open source

**[nuxt-miniapp-telegram-max](https://github.com/smotim/nuxt-miniapp-telegram-max)**
[![npm](https://img.shields.io/npm/v/nuxt-miniapp-telegram-max?style=flat-square)](https://www.npmjs.com/package/nuxt-miniapp-telegram-max) —
Nuxt module for mini apps in both Telegram and MAX from one codebase, with the plain website
as a third client. One SSR-safe API over both official SDKs, workarounds for what the real
clients do (init data cut short on Android, the launch hash set late on iOS, MAX's promise
rejections), a back button stack, and init data validation on the server with Web Crypto.
Extracted from production; published with npm provenance.

**[perepost](https://github.com/smotim/perepost)** — self-hosted Go bot that mirrors Telegram
channel posts to MAX channels: formatting, media, albums, many-to-many routes.

SDKs for Russian freight carriers that I use in production:

- [laravel-pecom](https://github.com/smotim/laravel-pecom) — PECOM API. Took over after the original
  package was abandoned; added shipment tracking models and keep it maintained
- [laravel-dellin](https://github.com/smotim/laravel-dellin) — Dellin API, extended with shipment tracking models
- [cdek-sdk-v2](https://github.com/smotim/cdek-sdk-v2) — CDEK API, fixes and localization improvements
- [sdk-kit-api](https://github.com/smotim/sdk-kit-api) — KIT API, order field mapping and model fixes

Contributions upstream:

- [SocialiteProviders](https://github.com/SocialiteProviders/Providers/pulls?q=is%3Apr+author%3Asmotim) —
  the Telegram provider in `socialiteproviders/openidconnect`
  ([#1495](https://github.com/SocialiteProviders/Providers/pull/1495)), Guzzle options for the OIDC
  HTTP client ([#1496](https://github.com/SocialiteProviders/Providers/pull/1496)), scopes configured as a string
  ([#1528](https://github.com/SocialiteProviders/Providers/pull/1528)); found and co-authored the fix for forged
  Mini App logins in TelegramWebApp ([#1524](https://github.com/SocialiteProviders/Providers/pull/1524),
  [GHSA-f984-xccj-9g6x](https://github.com/SocialiteProviders/Providers/security/advisories/GHSA-f984-xccj-9g6x))
- [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui/pulls?q=is%3Apr+author%3Asmotim) — panel UI: the clients table
  fitting 1536px in every language ([#7546](https://github.com/MHSanaei/3x-ui/pull/7546)), one global owner for
  shared card styles ([#7545](https://github.com/MHSanaei/3x-ui/pull/7545)), mobile drawer and DNS tables
  ([#7440](https://github.com/MHSanaei/3x-ui/pull/7440))
- [getsentry/sentry-php#2293](https://github.com/getsentry/sentry-php/pull/2293) — filter URL signatures
  (Laravel signed routes, presigned S3 URLs) from collected event data
- [laravel/mcp#358](https://github.com/laravel/mcp/pull/358) — stop sending structured content twice in `execute_tools` results
- [nuxt/module-builder#806](https://github.com/nuxt/module-builder/pull/806) — build modules under a path with
  spaces or non-ASCII characters
- [rectorphp/rector-src#8927](https://github.com/rectorphp/rector-src/pull/8927) — keep the parentheses of a
  ternary fallback when it becomes a coalesce
- [CarbonPHP/carbon#158](https://github.com/CarbonPHP/carbon/pull/158) — Russian plural forms for milliseconds and microseconds
- [max-bot-api-client-php](https://github.com/BushlanovDev/max-bot-api-client-php/pulls?q=is%3Apr+author%3Asmotim) —
  sync with Bot API schema 0.0.33, `editBotCommands`, mini app init data validation, Guzzle 8 support,
  skip updates that don't fit their model

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=smotim&hide_border=true)](https://github.com/smotim?tab=repositories)

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=smotim&layout=compact&hide_border=true&langs_count=6)](https://github.com/smotim?tab=repositories)

[github.com/smotim](https://github.com/smotim?tab=repositories) · [barzhahub.ru](https://barzhahub.ru)

</div>

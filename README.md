<div align="center">

<img src="assets/banner.svg" alt="EasyOutfit" width="100%">

<p>
  <a href="#english">🇬🇧 English</a> ·
  <a href="#русский">🇷🇺 Русский</a>
</p>

<p>
  <img src="https://img.shields.io/github/v/release/PerfLite/EasyOutfit?style=flat-square" alt="release">
  <img src="https://img.shields.io/github/license/PerfLite/EasyOutfit?style=flat-square" alt="license">
  <img src="https://img.shields.io/github/languages/top/PerfLite/EasyOutfit?style=flat-square" alt="language">
  <img src="https://img.shields.io/github/stars/PerfLite/EasyOutfit?style=flat-square" alt="stars">
  <img src="https://img.shields.io/github/downloads/PerfLite/EasyOutfit/total?style=flat-square" alt="downloads">
  <a href="https://www.nexusmods.com/skyrimspecialedition/mods/198594"><img src="https://img.shields.io/badge/Nexus_Mods-EasyOutfit-da8f35?style=flat-square&logo=nexusmods" alt="nexus"></a>
</p>

<p>
  <a href="https://www.nexusmods.com/skyrimspecialedition/mods/198594"><b>Nexus Mods</b></a> ·
  <a href="https://github.com/PerfLite/EasyOutfit/releases/latest"><b>⬇️ Download / Скачать</b></a> ·
  <a href="https://github.com/PerfLite/EasyOutfit/releases">📦 All releases / Все релизы</a>
</p>

</div>

## ⬇️ Download / Скачать

| File / Файл | Description / Описание | Link / Ссылка |
|---|---|---|
| `EasyOutfit-v1.0.0.zip` | Main mod release (Skyrim SE 1.5.97) · Основной архив мода (Skyrim SE 1.5.97) | [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198594) · [GitHub](https://github.com/PerfLite/EasyOutfit/releases/latest/download/EasyOutfit-v1.0.0.zip) |

> Older versions and changelogs: [Releases](https://github.com/PerfLite/EasyOutfit/releases) ·
> Старые версии и список изменений: [Релизы](https://github.com/PerfLite/EasyOutfit/releases)

---

## English

A native C++ SKSE64 plugin powered by [CommonLibSSE-ng](https://github.com/CharmedBaryon/CommonLibSSE-ng) for transmogrification and visual cosmetic outfit management in Skyrim Special Edition (1.5.97). Wear any gear for optimal stats while maintaining your preferred cosmetic appearance.

### Features

- **Seamless transmogrification**: replace the visual look of equipped armor and clothing without losing stats or enchantments.
- **In-game ImGui overlay**: intuitive interface integrated with [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352) (toggle with `F1` by default).
- **Multi-slot support & presets**: customize head, body, hands, feet, shield, amulets, rings, and switch between presets seamlessly.
- **Form transformation safety**: automatically suppresses cosmetic overrides during Werewolf (Beast Form) and Vampire Lord transformations.
- **JSON localization**: simple multi-language support (English, Russian) via `EasyOutfitStrings_<LANG>.json`.

### Install

#### Requirements

- [Skyrim Special Edition](https://store.steampowered.com/app/489830/) (`1.5.97`)
- [SKSE64](https://skse.silverlock.org/) (build `2.0.20` for 1.5.97)
- [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
- [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)

> **Important:** EasyOutfit is currently tested and supported strictly on **Skyrim SE 1.5.97**. Newer AE runtimes (1.6.x / 1.7.x) are currently **NOT** supported.

#### Steps

Install `EasyOutfit-v1.0.0.zip` via [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198594) using your mod manager (**Mod Organizer 2** or **Vortex**), or unpack the archive directly into your Skyrim `Data` directory:

```
https://www.nexusmods.com/skyrimspecialedition/mods/198594
```

### Build

```bash
xmake f -m release -y
xmake -y
```

### Credits

- [David J. Cobb](https://github.com/DavidJCobb/skyrim-outfit-system) — for the original *Skyrim Outfit System* and reverse-engineering the skinning hooks.
- [aers](https://github.com/aers/SkyrimOutfitSystemSE) — for the original Skyrim SE port of the outfit hooks.
- [gottyduke](https://www.nexusmods.com/skyrimspecialedition/mods/120352) — for [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352) and ImGui integration.
- [CharmedBaryon](https://github.com/CharmedBaryon) — for [CommonLibSSE-ng](https://github.com/CharmedBaryon/CommonLibSSE-ng).

### License

MIT — see [LICENSE](LICENSE).

<p align="right"><a href="#english">↑ Back to top</a> · <a href="#русский">Русский ↓</a></p>

---

## Русский

Нативный SKSE64-плагин на C++ (на базе [CommonLibSSE-ng](https://github.com/CharmedBaryon/CommonLibSSE-ng)) для трансмогрификации (косметических нарядов) в Skyrim Special Edition (1.5.97). Носите любые доспехи ради защиты и характеристик, сохраняя любимый внешний облик.

### Возможности

- **Бесшовный трансмог**: замена визуального вида надетой брони и одежды без потери статов и зачарований.
- **Внутриигровое меню ImGui**: удобное окно управления через [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352) (открытие по умолчанию по клавише `F1`).
- **Поддержка пресетов и всех слотов**: настройка шлема, кирасы, перчаток, сапог, щита, колец и амулетов с мгновенным переключением.
- **Совместимость с формами зверя и вампира**: автоматическое отключение визуального слоя при превращении в оборотня или Лорда-вампира.
- **JSON-локализация**: полная поддержка перевода интерфейса (Русский, English) через `EasyOutfitStrings_<ЯЗЫК>.json`.

### Установка

#### Требования

- [Skyrim Special Edition](https://store.steampowered.com/app/489830/) (`1.5.97`)
- [SKSE64](https://skse.silverlock.org/) (сборка `2.0.20` для 1.5.97)
- [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
- [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)

> **Важно:** EasyOutfit на данный момент строго протестирован и поддерживается для **Skyrim SE 1.5.97**. Версии AE (1.6.x / 1.7.x) в данный момент **НЕ** поддерживаются.

#### Шаги

Установите `EasyOutfit-v1.0.0.zip` со страницы [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198594) через ваш мод-менеджер (**Mod Organizer 2** или **Vortex**) либо распакуйте архив мода напрямую в папку `Data` игры:

```
https://www.nexusmods.com/skyrimspecialedition/mods/198594
```

### Сборка

```bash
xmake f -m release -y
xmake -y
```

### Благодарности

- [David J. Cobb](https://github.com/DavidJCobb/skyrim-outfit-system) — за оригинальный *Skyrim Outfit System* и реверс-инжиниринг хуков подмены брони.
- [aers](https://github.com/aers/SkyrimOutfitSystemSE) — за портирование хуков под Skyrim Special Edition.
- [gottyduke](https://www.nexusmods.com/skyrimspecialedition/mods/120352) — за [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352) и интеграцию ImGui.
- [CharmedBaryon](https://github.com/CharmedBaryon) — за библиотеку [CommonLibSSE-ng](https://github.com/CharmedBaryon/CommonLibSSE-ng).

### Лицензияя

MIT — см. [LICENSE](LICENSE).

<p align="right"><a href="#русский">↑ Наверх</a> · <a href="#english">English ↑</a></p>

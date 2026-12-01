# CadCraft language packs

The published translations for the CadCraft apps, CadCraft Studio and add-ons: 75 languages, one folder per locale.

```
<locale>/<layer>.json     {"@format":"cadcraft-lang-layer","@layer","@locale","s":{key:[translation, hash]}}
```

Layers: `core`, `studio`, `desktop`, `lib.<prefix>` (words shared by several apps), `app.<slug>` and `addon.<id>`.
The hash is the first 12 hex characters of the SHA-256 of the English sentence the entry translates. A build only takes an entry when
its own English hashes the same, so a pack never shows a translation of a sentence the build does not have.

Pack version of this snapshot: 2026.12.01.2209. The apps fetch packs from getcadcraft.com; this repository is the open, reviewable copy.

## Drafts

Most translations are machine-made drafts that native speakers have not reviewed yet, and the newest languages
(am, az, be, dv, gl, gn, hy, is, ka, kk, km, ky, mk, mn, ne, ps, si, so, tg, zu, and before them lt, lv, bs, mr, te, sq, af, fil, sw, uz, bg, et, sr-Latn, sr-Cyrl) most of all. Corrections are welcome: open an issue or a pull request
that changes the translation in the layer file and leaves the hash alone.

## Languages

| Locale | Language | Keys |
|---|---|---|
| af | Afrikaans | 78,226 |
| am | አማርኛ | 78,222 |
| ar | العربية | 78,141 |
| az | Azərbaycanca | 78,226 |
| be | Беларуская | 78,226 |
| bg | Български | 78,226 |
| bn | বাংলা | 78,141 |
| bs | Bosanski | 78,226 |
| ca | Català | 78,141 |
| cs | Čeština | 78,141 |
| da | Dansk | 78,141 |
| de | Deutsch | 78,141 |
| dv | ދިވެހި | 78,222 |
| el | Ελληνικά | 78,141 |
| es-ES | Español (España) | 78,141 |
| es-MX | Español (México) | 78,330 |
| et | Eesti | 78,226 |
| fa | فارسی | 78,141 |
| fi | Suomi | 78,141 |
| fil | Filipino | 78,226 |
| fr | Français | 78,141 |
| gl | Galego | 78,225 |
| gn | Avañeʼẽ | 78,221 |
| he | עברית | 78,141 |
| hi | हिन्दी | 78,141 |
| hr | Hrvatski | 78,141 |
| hu | Magyar | 78,141 |
| hy | Հայերեն | 78,226 |
| id | Bahasa Indonesia | 78,141 |
| is | Íslenska | 78,226 |
| it | Italiano | 78,194 |
| ja | 日本語 | 78,141 |
| ka | ქართული | 78,226 |
| kk | Қазақша | 78,226 |
| km | ខ្មែរ | 78,222 |
| ko | 한국어 | 78,141 |
| ky | Кыргызча | 78,226 |
| lo | ລາວ | 78,222 |
| lt | Lietuvių | 78,226 |
| lv | Latviešu | 78,226 |
| mk | Македонски | 78,226 |
| mn | Монгол | 78,226 |
| mr | मराठी | 78,226 |
| ms | Bahasa Melayu | 78,141 |
| my | မြန်မာ | 78,137 |
| nb | Norsk bokmål | 78,141 |
| ne | नेपाली | 78,226 |
| nl | Nederlands | 78,141 |
| pl | Polski | 78,141 |
| ps | پښتو | 78,222 |
| pt-BR | Português (Brasil) | 81,569 |
| pt-PT | Português (Portugal) | 78,141 |
| ro | Română | 78,141 |
| ru | Русский | 78,141 |
| si | සිංහල | 78,222 |
| sk | Slovenčina | 78,141 |
| sl | Slovenščina | 78,141 |
| so | Soomaali | 78,226 |
| sq | Shqip | 78,226 |
| sr-Cyrl | Српски (ћирилица) | 78,227 |
| sr-Latn | Srpski (latinica) | 78,226 |
| sv | Svenska | 78,141 |
| sw | Kiswahili | 78,222 |
| ta | தமிழ் | 78,141 |
| te | తెలుగు | 78,226 |
| tg | Тоҷикӣ | 78,226 |
| th | ไทย | 78,141 |
| tr | Türkçe | 78,141 |
| uk | Українська | 78,141 |
| ur | اردو | 78,141 |
| uz | Oʻzbekcha | 78,226 |
| vi | Tiếng Việt | 78,141 |
| zh-Hans | 简体中文 | 81,569 |
| zh-Hant | 繁體中文 | 78,141 |
| zu | isiZulu | 78,222 |

## License

Apache-2.0, see LICENSE.

## Trademarks

Product and company names in these translations (for example the file formats and programs CadCraft can exchange files with) belong to
their owners. They are used only to say which files or programs are meant. CadCraft is not affiliated with, endorsed by or derived
from them and contains none of their code.

# CadCraft language packs

The published translations for the CadCraft apps, CadCraft Studio and add-ons: 75 languages, one folder per locale.

```
<locale>/<layer>.json     {"@format":"cadcraft-lang-layer","@layer","@locale","s":{key:[translation, hash]}}
```

Layers: `core`, `studio`, `desktop`, `lib.<prefix>` (words shared by several apps), `app.<slug>` and `addon.<id>`.
The hash is the first 12 hex characters of the SHA-256 of the English sentence the entry translates. A build only takes an entry when
its own English hashes the same, so a pack never shows a translation of a sentence the build does not have.

Pack version of this snapshot: 2026.12.03.0435. The apps fetch packs from getcadcraft.com; this repository is the open, reviewable copy.

## Drafts

Most translations are machine-made drafts that native speakers have not reviewed yet, and the newest languages
(am, az, be, dv, gl, gn, hy, is, ka, kk, km, ky, mk, mn, ne, ps, si, so, tg, zu, and before them lt, lv, bs, mr, te, sq, af, fil, sw, uz, bg, et, sr-Latn, sr-Cyrl) most of all. Corrections are welcome: open an issue or a pull request
that changes the translation in the layer file and leaves the hash alone.

## Languages

| Locale | Language | Keys |
|---|---|---|
| af | Afrikaans | 78,211 |
| am | አማርኛ | 78,207 |
| ar | العربية | 78,126 |
| az | Azərbaycanca | 78,211 |
| be | Беларуская | 78,211 |
| bg | Български | 78,211 |
| bn | বাংলা | 78,126 |
| bs | Bosanski | 78,211 |
| ca | Català | 78,126 |
| cs | Čeština | 78,126 |
| da | Dansk | 78,126 |
| de | Deutsch | 78,126 |
| dv | ދިވެހި | 78,207 |
| el | Ελληνικά | 78,126 |
| es-ES | Español (España) | 78,126 |
| es-MX | Español (México) | 78,428 |
| et | Eesti | 78,211 |
| fa | فارسی | 78,126 |
| fi | Suomi | 78,126 |
| fil | Filipino | 78,211 |
| fr | Français | 78,126 |
| gl | Galego | 82,134 |
| gn | Avañeʼẽ | 82,134 |
| he | עברית | 78,126 |
| hi | हिन्दी | 78,126 |
| hr | Hrvatski | 78,126 |
| hu | Magyar | 78,126 |
| hy | Հայերեն | 78,211 |
| id | Bahasa Indonesia | 78,126 |
| is | Íslenska | 78,211 |
| it | Italiano | 78,179 |
| ja | 日本語 | 78,126 |
| ka | ქართული | 78,211 |
| kk | Қазақша | 78,211 |
| km | ខ្មែរ | 78,207 |
| ko | 한국어 | 78,126 |
| ky | Кыргызча | 78,211 |
| lo | ລາວ | 78,207 |
| lt | Lietuvių | 78,211 |
| lv | Latviešu | 78,211 |
| mk | Македонски | 78,211 |
| mn | Монгол | 78,211 |
| mr | मराठी | 78,211 |
| ms | Bahasa Melayu | 78,126 |
| my | မြန်မာ | 78,122 |
| nb | Norsk bokmål | 78,126 |
| ne | नेपाली | 78,211 |
| nl | Nederlands | 78,126 |
| pl | Polski | 78,126 |
| ps | پښتو | 78,207 |
| pt-BR | Português (Brasil) | 81,554 |
| pt-PT | Português (Portugal) | 78,126 |
| ro | Română | 78,126 |
| ru | Русский | 78,126 |
| si | සිංහල | 78,207 |
| sk | Slovenčina | 78,126 |
| sl | Slovenščina | 78,126 |
| so | Soomaali | 78,211 |
| sq | Shqip | 78,211 |
| sr-Cyrl | Српски (ћирилица) | 78,212 |
| sr-Latn | Srpski (latinica) | 78,211 |
| sv | Svenska | 78,126 |
| sw | Kiswahili | 78,207 |
| ta | தமிழ் | 78,126 |
| te | తెలుగు | 78,211 |
| tg | Тоҷикӣ | 78,211 |
| th | ไทย | 78,126 |
| tr | Türkçe | 78,126 |
| uk | Українська | 78,126 |
| ur | اردو | 78,126 |
| uz | Oʻzbekcha | 78,211 |
| vi | Tiếng Việt | 78,126 |
| zh-Hans | 简体中文 | 81,554 |
| zh-Hant | 繁體中文 | 78,126 |
| zu | isiZulu | 78,207 |

## License

Apache-2.0, see LICENSE.

## Trademarks

Product and company names in these translations (for example the file formats and programs CadCraft can exchange files with) belong to
their owners. They are used only to say which files or programs are meant. CadCraft is not affiliated with, endorsed by or derived
from them and contains none of their code.

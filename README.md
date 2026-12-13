# Hackintool · Spanish localization

**[Ben Baker (headkaze)](https://github.com/benbaker76/Hackintool)** develops Hackintool. The official application already includes Spanish. This repository contains a proposed revision for **5.0.13**, based on [451cb8b](https://github.com/benbaker76/Hackintool/tree/451cb8ba1ef52994c4186bac7ffec768fb5deb65).

[Descargar ZIP](https://github.com/kaoskinkae/Hackintool-es/archive/refs/heads/main.zip) · [Instalación en castellano](INSTALACION.md) · [Review the file](es.lproj/Localizable.strings) · [Upstream request #262](https://github.com/benbaker76/Hackintool/issues/262)

## Review status · 13 December 2026

**Submitted for review.** The request covers the revised Spanish resource and translator attribution in the README and application credits. Official inclusion of this revision is pending.

## What changed

| English key | Previous Spanish | Revised Spanish |
| --- | --- | --- |
| Paste | Cortar | Pegar |
| Delete | Apagar | Eliminar |
| Import | Información general del códec de audio | Importar |
| Red | Magnenta | Rojo |
| Purple | Rojo | Morado |
| Battery Life | Vide la de la Bateria | Autonomía de la batería |

The review compared all 11 language tables. The English table contains 64 explicit entries, mainly tooltips. Many other strings use their English text as the key. German and French supplied the reference order for the 34 section headings. Blank lines separate the sections.

All 820 existing Spanish keys were retained. **245 values changed** and five keys were added, bringing the total to **825 distinct keys**.

- Four English tooltips cover VRAM, IGPU injection and two connector power settings.
- The model section now includes `Maximum Windows`, also present in German and French.

## Validation and testing

The file passed macOS `plutil -lint`, format placeholder checks and a key comparison with the installed 5.0.13 resource. Window layout and text clipping still need visual testing. Use a duplicate of the app and replace only `Contents/Resources/es.lproj/Localizable.strings`. Keep the original credits and application intact.

## Credits

Hackintool and its original resources © 2019 Ben Baker · [MIT license](LICENSE.md). Thanks to the upstream contributors and language maintainers.

<sub>Original manual Spanish translation by [kaoskinkae](https://github.com/kaoskinkae) · Revision assisted by OpenAI Codex</sub>

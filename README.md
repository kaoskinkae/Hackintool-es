# Hackintool · Spanish localization

**[Ben Baker (headkaze)](https://github.com/benbaker76/Hackintool)** develops Hackintool. The official application already includes Spanish. **[Hackintool 5.0.14](https://github.com/benbaker76/Hackintool/releases/tag/5.0.14) ships the revised Spanish translation.** No manual installation is needed.

[Guía en castellano](INSTALACION.md) · [Maintainer’s confirmation](https://github.com/benbaker76/Hackintool/issues/262) · [Current upstream file](https://github.com/benbaker76/Hackintool/blob/master/Hackintool/es.lproj/Localizable.strings)

Ben Baker merged the [translation attributed to kaoskinkae](https://github.com/benbaker76/Hackintool/commit/53a7b22) and [corrected several tooltip typos](https://github.com/benbaker76/Hackintool/commit/a7df2d4). This repository preserves the corrected 5.0.14 file. Use the current upstream file for future changes.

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

## Credits

Hackintool and its original resources © 2019 Ben Baker · [MIT license](LICENSE.md). Thanks to the upstream contributors and language maintainers.

<sub>Original manual Spanish translation by [kaoskinkae](https://github.com/kaoskinkae) · Revision assisted by OpenAI Codex</sub>

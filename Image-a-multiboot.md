# Image a multiboot

## Image z internetu

Jako *Flash Online* v přijímači: openATV, OpenPLi, OpenViX, OpenBH, OpenHDF, OpenSPA, TeamBlue podle modelu přijímače.

- výběr **slotu** u multibootu, kontrola místa (výzva k vložení USB flashky, nebo rozbalení do RAM, když se vejde),
- u starých image nabídne **obnovu z USB** (recovery) – do přijímače se posílá jen ZIP.

## Nahrání image ze ZIPu

Záloha image z počítače nebo už uložená v přijímači, přes `ofgwrite`: kontrola modelu a místa, výběr slotu a restart do něj, **zkouška nanečisto**.

**Do neběžícího slotu bez flashky** (multiboot na eMMC): slot se naformátuje a image se zapíše přímo z počítače. Podporované jsou i **sloty na USB**.

## Multiboot sloty

Přehled slotů s obsahem hned po připojení, **spuštění jiného slotu**, vyprázdnění neběžícího slotu.

## Záloha image

Jako *Software → Záloha image*: běžící systém i jiný slot, **rovnou do počítače** (bez disku a flashky v přijímači) nebo na disk přijímače, s průběhem. Mazání záloh jednotlivě i najednou.

## Záloha nastavení a pluginů

Jako *Software → Zálohovat nastavení*: záloha nastavení a seznamu doinstalovaných pluginů, obnova do běžícího systému, stažení do počítače a nahrání zpět. **Po nahrání image se nastavení samo obnoví** v novém image.

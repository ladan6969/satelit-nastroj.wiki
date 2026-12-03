# Emulátory a softcamy

## Stav softcamu

Co běží a jak dlouho, verze, **čtečky a klienti** z webového rozhraní **OSCamu, NCamu i CCcamu**, stav **CI slotů** (modul, karta, který tuner). Restart softcamu s ověřením, že nový proces opravdu naběhl.

## Konfigurace

- úprava souborů OSCamu/NCamu (`oscam.server`, `oscam.user`, `oscam.conf`…) se zálohou původního souboru, log,
- **jména kanálů** do `oscam.srvid` / `srvid2` s vrácením,
- smazání konfiguračního souboru.

## Převod mezi emulátory

Převod nastavení **CCcam ↔ newcamd ↔ OSCam ↔ NCam** (řádky C:/N:/F: ↔ `oscam.server` / `oscam.user`):

- ze souboru načteného z přijímače nebo vloženého textu,
- převod OSCam → CCcam vezme `oscam.server` i `oscam.user` **najednou**, opačně se program zeptá,
- **kontrola portů** – upozorní, když port pro kamarády v `oscam.conf` nesedí s CCcamem nebo ho drží jiný program.

## Záloha a obnova

- uložení celého nastavení softcamu do počítače (ZIP s plnými cestami) a obnova z něj – i do čerstvého image,
- **obnova ze staré zálohy přijímače**: ZIP, RAR, TAR, TAR.GZ, TAR.BZ2 i **celá záloha image** – program v ní najde emulátory (binárky i nastavení) a nabídne je po skupinách podle emulátoru,
- obnova do zvolené složky (záloha z jiného přijímače nebo image).

Pokud emulátor ze zálohy nejde do nového image nainstalovat (balíček pro jinou verzi systému), program to vysvětlí a poradí obnovit jen nastavení a emulátor nainstalovat ze softcam feedu.

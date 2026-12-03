# Přijímač

## Přehled

Hned po připojení: model, image, volné místo na discích a USB, volná vnitřní paměť (flash) a RAM a obsah **multiboot slotů** (který image je v kterém slotu, který běží – jiný slot jde rovnou spustit).

## Pomocník E2 Studia v přijímači

Malý plugin, přes který program ovládá Enigmu přímo: Fast Scan proběhne hned bez uspání přijímače (asi 30 s), přehledy se po úpravách načtou okamžitě, nepotřebuje webové rozhraní. Nic neposlouchá na síti. Instalace jednou restartuje GUI, jde kdykoli odebrat. Používá ho i automatický DiSEqC, hledání kanálů a stav CI slotů.

## Heslo root a klíč

- **Změna hesla** – staré heslo se ověří přihlášením, nové se zadá 2×; program ho ověří a hned používá.
- **SSH klíč** – uložení nebo odebrání klíče programu (přihlášení bez hesla).

## Rodičovský zámek a PIN

Enigma2 má **jeden PIN** pro všechno. Program ukáže, co přesně zamyká, a umožní zapnout:

- **zámek kanálů** (vybrané kanály chtějí PIN),
- **zámek menu** – a po částech: jen Nastavení, hlavní menu, pluginy… Takže jde třeba jen zabránit vstupu do nastavení a ostatní nechat volně.

Platí pro openATV, OpenPLi i OpenViX (rozdíly mezi nimi program zohlední).

## Disky

Přehled disků a oddílů (i USB flashek):

- připojit (do `/media/<jméno>`), volitelně **natrvalo** – i po restartu,
- odpojit (když disk něco používá, nabídne odpojení se zastaveným GUI),
- zrušit připojení po startu,
- **formátovat** celý disk nebo oddíl (ext4, FAT32, exFAT).

Původní `/etc/fstab` se před změnou zálohuje.

## Uvolnit vnitřní paměť

Přesune pluginy z Extensions a picony na disk nebo USB a na původním místě nechá odkaz – po jednom nebo vše najednou, s vrácením. Přesouvá jen to, bez čeho Enigma2 vždy naběhne (ne systém, skiny, OpenWebif ani pluginy, na které systém či skin odkazuje). Na disk s FAT/exFAT jen picony.

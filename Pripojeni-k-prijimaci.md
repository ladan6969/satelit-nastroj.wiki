# Připojení k přijímači

## Najít přijímač

Tlačítko **Najít** projde všechny místní sítě počítače (ne VPN) a ukáže přijímače, které odpovídají na SSH nebo na webové rozhraní. U každého je vidět IP a – pokud to jde zjistit – název a model (z OpenWebif nebo z dřívějšího připojení). Adresu lze zadat i ručně.

## Přihlášení

- Zadejte heslo uživatele **root** a stiskněte **Připojit** (nebo Enter).
- Okno ukazuje průběh po krocích: `SSH ✓ · telnet ✓ · FTP ✓ · web ✓`. Když se něco nepovede, uvidíte, který port přijímač nepustil.
- Po připojení je vlevo dole **model, image a IP** (např. „GigaBlue UE 4K · OpenPLi 9.2 · IP“).

### Přihlášení klíčem

Po prvním připojení program nabídne uložit do přijímače svůj **SSH klíč**. Pak se příště připojí bez hesla. Klíč jde kdykoli odebrat v sekci *Přijímač → Heslo root a klíč*.

### Špatné heslo

Heslo z přijímače vyčíst nejde. Program ukáže **návod, kde heslo nastavit přímo v menu přijímače**, podle toho, jaký image běží (openATV, OpenPLi, OpenViX…).

### Čerstvě nahraný image bez hesla

Když root nemá heslo a přijímač pouští jen telnet, program heslo nastaví přes telnet sám a pak se připojí přes SSH.

## Podporované image

openATV, OpenPLi, OpenViX a další image z rodiny OE-Alliance (OpenBH, OpenHDF, OpenSPA, TeamBlue…). Program pozná, jaký image běží, a nabízí jen to, co v něm dává smysl.

## Odpojit, restart

- **Odpojit** – u tlačítka Připojit i v levém panelu; okno se vrátí na začátek. Nejde, dokud běží nějaká úprava.
- **Restart GUI** a **Restart přijímače** – v levém panelu pod připojeným přijímačem.

# Časté otázky

**Program přijímač nenajde.**
Přijímač musí být zapnutý (ne v hlubokém spánku) a ve stejné síti. Zkuste zadat IP ručně (najdete ji v přijímači v *Nastavení → Síť*). Program hledá ve všech místních sítích počítače, ne přes VPN.

**Hlásí špatné heslo.**
Heslo uživatele root nastavíte v menu přijímače – program po chybě ukáže přesný postup pro váš image. U čerstvého image bez hesla ho program nastaví sám přes telnet.

**Připojení visí na „Připojuji…“.**
Okno ukazuje, který krok (SSH, telnet, FTP, web) se nepovedl. Některé přijímače mají SSH vypnuté – zapněte ho v přijímači, nebo použijte telnet.

**Při instalaci emulátoru ze zálohy: „nothing provides libcrypto3 / libc6 …“.**
Balíček je pro jinou verzi systému (záloha z jiného image). Obnovte jen nastavení a emulátor nainstalujte v *Pluginy a softcamy → Softcamy*.

**Program hlásí starou verzi, i když vyšla nová.**
Zkontroluje se GitHub i záložní server a vezme se novější. Když to přesto nesedí, zavřete program a spusťte ho znovu za pár minut (mezipaměť).

**Windows 7 / 8.**
Použijte `e2studio-win7.exe`. Okno potřebuje novější prohlížeč – starý program upozorní.

**Změní program něco bez mého potvrzení?**
Ne. Před změnami se zálohuje původní stav a většina úprav jde vrátit (picony, srvid, seznam kanálů, disky, paměť).

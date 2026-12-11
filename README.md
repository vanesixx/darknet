# Windows 11 simulátor + DARKNET SECURITY QUEST

Interaktivní webová simulace počítače s Windows 11 a vzdělávací hra o bezpečném používání VPN a Tor Browseru. Vše běží lokálně v prohlížeči v jednom souboru `windows11.html` (HTML + CSS + JavaScript, bez frameworků a bez instalace).

> **Důležité:** Jde o čistou simulaci. Hra se nepřipojuje k žádnému serveru, nestahuje žádné skutečné programy, nepracuje se skutečným darknetem a neukládá žádné skutečné osobní údaje ani hesla.

## Spuštění

### Ve WebStormu
1. Otevřete nebo vytvořte projekt a přetáhněte `windows11.html` do panelu **Project**.
2. Otevřete soubor a klikněte na ikonu prohlížeče v pravém horním rohu editoru (nebo **Open in → Browser**).

### Bez WebStormu
Soubor `windows11.html` stačí otevřít dvojklikem v libovolném moderním prohlížeči (Chrome, Edge, Firefox).

## Co simulátor umí

**Plocha a systém**
- Přesouvatelné ikony, dvojklik pro otevření, pravé tlačítko (kontextová nabídka)
- Nová složka a nový dokument, přejmenování, mazání
- Hlavní panel: Start, vyhledávání, připnuté a otevřené aplikace, hodiny s kalendářem
- Start menu s hledáním aplikací a souborů, vypnutí a restart
- Rychlé nastavení: Wi-Fi, Bluetooth, režim letadlo, noční osvětlení, hlasitost, jas
- Okna: přesun, změna velikosti, minimalizace, maximalizace, zavření, **Alt + Tab** (záložně **Alt + W**)

**Aplikace**
- Průzkumník souborů (složky, kopírování, přesun, koš)
- Google Chrome (panely, historie, simulované weby)
- Poznámkový blok, Kalkulačka, Správce úloh, Malování, Terminál (CMD)
- Nastavení (personalizace, tapeta, Wi-Fi, Bluetooth, zvuk, displej, systém)

**Design**
- Obrazovka zasazená do monitoru na herním stole s RGB podsvícením
- Neonová růžovo-fialová paleta, čtyři tapety
- Na malých obrazovkách se rámeček monitoru skryje

## DARKNET SECURITY QUEST

Příběhová hra, ve které se hráč učí bezpečnost. Spustíte ji ikonou **Security Quest** na ploše nebo na hlavním panelu.

| Quest | Obsah |
|---|---|
| 1 – Příprava počítače | Nastavení: aktualizace, Zabezpečení Windows, firewall, kontrola virů, osobní údaje, pravidla VM |
| 2 – VPN | V Chromu najít důvěryhodnou VPN mezi falešnými, nainstalovat, zapnout, zkontrolovat stav |
| 3 – Tor Browser | Stáhnout z oficiálního webu, ověřit zdroj a kontrolní součet, nainstalovat |
| 4 – Bezpečnostní kontrola | 7 otázek s vysvětlením a možností opakování |
| 5 – Simulovaný darknet | Tor Browser s 6 fiktivními .onion stránkami |
| Mise A–F | Neznámý soubor, falešná stránka, osobní údaje, podezřelý odkaz, phishing, bezpečnostní incident |

**Herní systém:** XP, 5 levelů (Beginner → Darknet Security Expert), bezpečnostní skóre, procentuální postup, achievementy, odemykání questů a možnost questy opakovat.

**Tip:** Aktuální cíl je vždy vidět nahoře v okně Security Quest.

## Ukládání dat

Nastavení, tapeta, soubory, postup ve hře i XP se ukládají do `localStorage` prohlížeče pod klíčem `w11`. Úplný reset: **Nastavení → Systém → Obnovit výchozí stav** (nebo smazání dat webu v prohlížeči).

## Struktura kódu

Soubor je rozdělený do sekcí (v pořadí v `<script>`):

1. Stav a pomocné funkce (`S`, `save`, `F` – virtuální souborový systém)
2. Plocha a ikony (`icons`, `ctx`)
3. Správce oken (`open`, `focus`, `close`, `rtb`)
4. Systémové panely (Start, rychlé nastavení, kalendář, napájení)
5. Aplikace (`explorer`, `notepad`, `chrome`, `calc`, `taskmgr`, `paint`, `cmd`, `settings`) registrované v objektu `APPS`
6. Herní režim: `QD` (definice questů), `Q` (události, XP, achievementy), `runSet` (engine otázek), `questApp`, `vpnApp`, `installer`, `torApp`

**Přidání nové aplikace:** napište funkci `(el, w, arg)` a zaregistrujte ji do `APPS`.
**Přidání nového questu:** přidejte položku do pole `QD` a z kódu volejte `Q.ev('id_kroku')`.

## Možná rozšíření

- Rozdělení na `index.html`, `style.css`, `app.js`
- Více simulovaných webů v Chromu, drag & drop souborů mezi okny, zamykací obrazovka
- Tmavý režim uvnitř aplikací

## Poznámka

Zdrojové texty o bezpečnosti jsou zjednodušené a slouží pouze ke vzdělávání. V reálném světě používejte jen oficiální a ověřené zdroje softwaru.

## Chybějící kroky

- Dodělat simulaci darkwebu
- Přidat questy na deepweb
- Přidat simulaci ukradení osobních údajů
  

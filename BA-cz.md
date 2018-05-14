# R  I  D  S: *Byznys analýza*
###### Rezervační a informační divadelní systém

<details open>
<summary>Obsah</summary>
<ol>
<li><a href="#description">Popis projektu</a></li>
<li><a href="#sense">Zdůvodnění smysluplnosti</a></li>
<li><a href="#contracter">Charakteristika zadavatele</a></li>
<li><a href="#goals">Byznys cíle projektu</a></li>
<li><a href="#requirements">Byznys požadavky</a></li>
<li><a href="#implementation">Návrh implementace</a></li>
<li><a href="#finance">Finance</a></li>
<li><a href="#risks">Rizika projektu</a></li>
<li><a href="#benefits">Přínosy projektu</a></li>
</ol>
</details>

## <a title="description"></a>Popis projektu
RIDS je projektem, umožňující konkrétnímu divadlu poskytnuti informaci o vlastních představeních. Nejdůležitější části RIDSu je jednoduché zajištění možnosti rezervace místa ke představení online.
### Současný stav
Poskytování veškeré informaci, rezervace a prodej se koná prostřednictvím sociálních sítě a osobních kontaktů. Počet návštěvníků není vysoký. 
### Budoucí stav
Kromě sociálních síti, rezervace míst a poskytování informace se bude konat přes RIDS. Snadnost použití přivede k zvýšení počtu návštěvníků a vůbec zájemců o divadlo.

## <a title="sense"></a>Zdůvodnění smysluplnosti
Zařízení RIDSu zajistí rozšíření vlivu v informační oblasti, zvětšení počtu zákazníků, což přináší velkou řadu potenciálních možností, jakož jsou např. popularizace a propagace zákaznických kulturních myšlenek, příchod nových herců, zvětšení příjmu např. přes reklamu. V neposlední řadě stojí taky zmenšení času, stráveného řízením divadla.

## <a title="contracter"></a>Charakteristika zadavatele
Zadavatel je malá skupina amatérů: pár manažeru a divadelní herci, kteří mají zájem o divadelní umění a stavějí  1-2 představení každé tři měsíce. Táto aktivita není momentálně moc zisková, co zadavatel má zájem změnit z rozšířením oblasti své činnosti.

## <a title="goals"></a>Byznys cíle projektu
1. Zvýšit návštěvnost divadla
2. Zvýšit příjmy divadla
3. Zjednodušit proces rezervace míst v divadle
4. Zjednodušit proces poskytnutí informaci o představeních a divadle samotném
5. Získat statistiku z představení

## <a title="requirements"></a>Byznys požadavky
* Klient
    1. Jako klient potřebuji rychlý a jednoduchý způsob rezervace místa
    2. Jako klient potřebuji mít možnost snadného získání informace o představeních
    3. Jako klient potřebuji dostávat oznámení o nových představeních
    4. Jako klient potřebuji mít možnost ponechání recenze
    5. Jako klient potřebuji mít možnost přečíst recenze jiných uživatele
    6. Jako klient potřebuji vědět stav vyřízení své objednávky
    7. Jako klient potřebuji mít možnost stornování nebo změny své objednávky
    8. Jako klient potřebuji zkrátit čas, který ztrácím ve frontě za lístkem před začátkem představení
* Manažer divadla
    1. Jako manažer potřebuji jednoduchým způsobem řídit objednávku klientu
    2. Jako manažer potřebuji mít možnost kontaktovat klienty
    3. Jako manažer potřebuji mít možnost přidávat, měnit a mazat informace o představeních, halách a o divadle vůbec; tato informace se bude zobrazovat klientům
    4. Jako manažer potřebuji dostávat statistiku navštěvování představení
    5. Jako manažer potřebuji zrychlit prodej lístků před  začátkem představení
    6. Jako manažer potřebuji získávat zpětnou vazbu o představeních

## <a title="implementation"></a>Návrh implementace
### *Webové stránky divadla + webová aplikace pro správce (manažera)*

##### Technologie:
* Formální zpracování: HTML5
* Grafické zpracování: SCSS
* Aplikační logika: 
* Frontend: Angular 5 applikace, typescript
* Backend: PHP 7
* Databáze: MySQL
* Server: Apache

##### Popis:
Bude postavený Apache server - host jak webových stránek divadla, tak i aplikaci pro správce. Data budou ukládaná v relační databáze MySql. Budou vytvořena dvě Angular aplikaci: pro klienty a pro správce. Samozřejmnou výhodou je multiplatformnost a snadnost použití. Nasázení novějších verzí  aplikace v budoucnu je v tomto případě dost jednoduche. Nevýhodou je závislost na internetu a velka skupina platform, pro každé z nichž je třeba zajišťovat funkčnost.

## <a title="finance"></a>Finance
##### Příjmy
Vzhledem k lepší reklamě a pohodlnějšímu způsobu prodeje vstupenek očekáváme zvýšení počtu vyprodaných lístků o 20-25%. Zvýšení popularity pak způsobí ještě větší zvýšení popularity. Za aktuální ceny lístku (200,-) a průměrného počtu vyprodaných lístků (50).

Za  první představení očekáváme tedy:

***TABLE SHOULD BE HERE***

##### Náklady
* Počáteční náklady

***TABLE SHOULD BE HERE***

* Údržba applikaci

***TABLE SHOULD BE HERE***

## <a title="risks"></a>Rizika projektu
* Divadelní firma může být mezi veřejností nedostatečně pozoruhodná, a proto nepřinese více zákazníků;
* Sebraná uživatelská data (feedback) nemusí přímo vést ke zvýšení úspěchu v marketingu.
* Podobně může uživatelská zpětná vazba neposkytnout žádné užitečné informace.  

## <a title="benefits"></a>Přínosy projektu
Sice projekt je z finančního hlediska na začátku investici, je to důležitá věc pro kterekoliv pokračování v rozvoji divadla. Větší popularita vede k ještě větší popularitě, což je pozitivní jak pro divadelní kulturní cíle, tak i pro finance. Volitelná reklama taky bude mít tím větší efekt a přínos, čím víc je zákazníků.
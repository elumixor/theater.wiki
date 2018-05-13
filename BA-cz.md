# R  I  D  S
###### Rezervační a informační divadelní systém
Business analýza

<details open>
<summary>Obsah</summary>
<ol>
<li><a href="#description">Popis projektu</a></li>
<li><a href="#sense">Zdůvodnění smysluplnosti</a></li>
<li><a href="#contracter">Charakteristika zadavatele</a></li>
<li><a href="#businessGoals">Business cíle projektu</a></li>
<li><a href="#businessRequirements">Business požadavky</a></li>
<li><a href="#implementation">Návrh implementace</a></li>
<li><a href="#finance">Finance</a></li>
<li><a href="#risks">Rizika projektu</a></li>
<li><a href="#benefits">Přínosy projektu</a></li>
</ol>
</details>

# Popis projektu

RIDS je projektem, umožňující konkrétnímu divadlu poskytnuti informaci o vlastních představeních. Nejdůležitější části RIDSu je jednoduché zajištění možnosti rezervace místa ke představení online.
Současný stav
Poskytování veškeré informaci, rezervace a prodej se koná prostřednictvím sociálních sítě a osobních kontaktů. Počet návštěvníků není vysoký. 
Budoucí stav
Kromě sociálních síti, rezervace míst a poskytování informace se bude konat přes RIDS. Snadnost použití přivede k zvýšení počtu návštěvníků a vůbec zájemců o divadlo.
Zdůvodnění smysluplnosti
Zařízení RIDSu zajistí rozšíření vlivu v informační oblasti, zvětšení počtu zákazníků, což přináší velkou řadu potenciálních možností, jakož jsou např. popularizace a propagace zákaznických kulturních myšlenek, příchod nových herců, zvětšení příjmu např. přes reklamu. V neposlední řadě stojí taky zmenšení času, stráveného řízením divadla.
Charakteristika zadavatele
Zadavatel je malá skupina amatérů: pár manažeru a divadelní herci, kteří mají zájem o divadelní umění a stavějí  1-2 představení každé tři měsíce. Táto aktivita není momentálně moc zisková, co zadavatel má zájem změnit z rozšířením oblasti své činnosti.
Business cíle projektu
Zvýšit návštěvnost divadla
Zvýšit příjmy divadla
Zjednodušit proces rezervace míst v divadle
Zjednodušit proces poskytnutí informaci o představeních a divadle samotném
Získat statistiku z představení
Byznys požadavky
Klient
Jako klient potřebuji rychlý a jednoduchý způsob rezervace místa
Jako klient potřebuji mít možnost snadného získání informace o představeních
Jako klient potřebuji dostávat oznámení o nových představeních
Jako klient potřebuji mít možnost ponechání recenze
Jako klient potřebuji mít možnost přečíst recenze jiných uživatele
Jako klient potřebuji vědět stav vyřízení své objednávky
Jako klient potřebuji mít možnost stornování nebo změny své objednávky
Jako klient potřebuji zkrátit čas, který ztrácím ve frontě za lístkem před začátkem představení
Manažer divadla
Jako manažer potřebuji jednoduchým způsobem řídit objednávku klientu
Jako manažer potřebuji mít možnost kontaktovat klienty
Jako manažer potřebuji mít možnost přidávat, měnit a mazat informace o představeních, halách a o divadle vůbec; tato informace se bude zobrazovat klientům
Jako manažer potřebuji dostávat statistiku navštěvování představení
Jako manažer potřebuji zrychlit prodej lístků před  začátkem představení
Jako manažer potřebuji získávat zpětnou vazbu o představeních
Návrh implementace
Webové stránky divadla + webová aplikace pro správce (manažera)
Technologie:
Formální zpracování: HTML5
Grafické zpracování: SCSS
Aplikační logika: 
Frontend: Angular 5 applikace, typescript
Backend: PHP 7
Databáze: MySQL
Server: Apache
Bude postavený Apache server - host jak webových stránek divadla, tak i aplikaci pro správce. Data budou ukládaná v relační databáze MySql. Budou vytvořena dvě Angular aplikaci: pro klienty a pro správce. Samozřejmnou výhodou je multiplatformnost a snadnost použití. Nasázení novějších verzí  aplikace v budoucnu je v tomto případě dost jednoduche. Nevýhodou je závislost na internetu a velka skupina platform, pro každé z nichž je třeba zajišťovat funkčnost.
Finance
### <a name="tith"></a>This is the Heading
Příjmy
Vzhledem k lepší reklamě a pohodlnějšímu způsobu prodeje vstupenek očekáváme zvýšení počtu vyprodaných lístků o 20-25%. Zvýšení popularity pak způsobí ještě větší zvýšení popularity. Za aktuální ceny lístku (200,-) a průměrného počtu vyprodaných lístků (50).
Za  první představení očekáváme tedy:


Náklady
Počáteční náklady



Údržba applikaci


Rizika projektu
Divadelní firma může být mezi veřejností nedostatečně pozoruhodná, a proto nepřinese více zákazníků;
Sebraná uživatelská data (feedback) nemusí přímo vést ke zvýšení úspěchu v marketingu.
Podobně může uživatelská zpětná vazba neposkytnout žádné užitečné informace.  
Přínosy projektu
Sice projekt je z finančního hlediska na začátku investici, je to důležitá věc pro kterekoliv pokračování v rozvoji divadla. Větší popularita vede k ještě větší popularitě, což je pozitivní jak pro divadelní kulturní cíle, tak i pro finance. Volitelná reklama taky bude mít tím větší efekt a přínos, čím víc je zákazníků.
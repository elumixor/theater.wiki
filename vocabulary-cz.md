* Seat = sedadlo, místo v řádě v halu. Stavy:
    * Seat.H = (Hidden) skrýte, není dostupné pro rezervaci. Jsou pouřivané pro vytvoření specifické polohy a rozmíštěni (offset) dálších sedadl. Ve skutečnosti předpokladáme, že nebude v tom místě sedadlo, ale např. průchod mezí řády. 
    * Seat.B = (Booked) rezervované sedadlo, není dostupné pro dálší rezervací.
* Layout = poloha a rozmištění sedadl v halu. Hala se skládá z řádů sedadl. Každá řáda ma nějaký počet sedadl. Sedadla na začatku nejsou evidaváné jako samostatné entity. Entity sedadl jsou vytvořeny pokud:
    * Jsou označené jako 
* Order = rezervační požadávek. Entita, která popísuje žádost klienta rezerovvat si místo na konkretní seáns. Stávy:
    * Order.W = (Waiting) čekájící: klient si výbral místa na konkretním seánsu a odeslal požadavek na server k potvrzení správcem. 
    * Order.F = (conFirmed) potvrzená: správce dostal požadavek, kontaktoval klienta a potvrdil žadost.
    * Order.R = (Rejected) odmitnutá: správce dostal požadavek, potvrzení žádost se ale nepovedlo.
    * Order.C =  (Canceled) stornováná - správce stornoval žádost třeba kvůli souvislé zpravě od klienta.
* !Session = kontretní akce, na které se hraje určité představení, má úrčitý čas začátku, konce a délku
* !Performance = “abstraktní” úmělecké dílo (?) představení, má svůj název, popís atd.
* User = uživatel systému (webové stránky). 
* User.REG = (REGistered) User, který se zaregistroval v systému.
* Review = recenze: nazor User.REG-a na nějaký Performance, obsahující text a hodnocení (1 - 10). 
    * Poznámka: Client.REG může napsat vlastní názor na nějký Performance, jenom pokud měl navázaný Order.F a souvisící Session jíž proběhla.
* ALT = (Auto Logout Time) čas po poslední uživatelské akce, po uplýnutí kterého User.REG bude automatický odhlášen.
* Admin = Správce systému.
* System.U = (User System) systém, použivaný uživateli, webová stránka divadla.
* System.A = (Administrative System) systém pro správce.
* System.EXT = (EXTernal System) extérní systém: email, telefonické volání apod.
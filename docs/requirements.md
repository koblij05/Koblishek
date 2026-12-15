# Požadavky

Požadavky e-shopu Koblishek: jak jsou spravovány a jejich úplný katalog. Požadavky vycházejí z Business Case v [README](../README.md#popis-problému) a jsou zakresleny v [architektuře](architecture.md).

Obsah:

1. [Správa požadavků](#1-správa-požadavků)
2. [Katalog požadavků](#2-katalog-požadavků)

## 1. Správa požadavků

### 1.1 Volba nástroje

Požadavky jsou vedeny v **GitHub Issues** (každý požadavek je jedno issue) a jejich stav se sleduje v **GitHub Projects** na stávajícím [Kanbanu projektu](https://github.com/users/koblij05/projects/2).

Důvody výběru:

- **Jedno místo pro vše.** Kód, dokumentace, diagramy, úkoly v Kanbanu i požadavky jsou na GitHubu. Není potřeba další systém, účet ani poplatek a požadavky jsou vedle kódu, který je realizuje.
- **Sledovatelnost.** Issue má stabilní číslo a adresu. Commity a pull requesty na něj odkazují (`#12`, `Closes #12`), změny a komentáře se ukládají do historie issue.
- **Atributy a filtrování.** Štítky nesou typ, prioritu MoSCoW, stav a komponentu. Podle nich lze seznam filtrovat a v Projectu seskupovat.
- **Přístup pro čtení.** Repozitář je veřejný, issues lze číst bez pozvánky a bez přihlášení.

Zvažované alternativy:

| Nástroj | Přednosti | Proč nebyl zvolen |
| --- | --- | --- |
| Jira | rozsáhlé nastavení workflow a typů požadavků (epic, story), reporty | samostatný systém s vlastním účtem, pro malý projekt zbytečně složitý; vazba na kód vyžaduje propojení s GitHubem |
| Azure DevOps | úplná správa požadavků a backlogů, CI/CD | samostatná platforma vedle GitHubu, pro jednoho vývojáře zbytečně rozsáhlá |
| Trello | jednoduché Kanban desky | omezené vlastní atributy a slabší sledovatelnost, požadavky by byly odděleny od kódu |
| Notion | flexibilní databáze s vlastními atributy | vazbu na commity a verzování požadavků by bylo nutné dělat ručně |

### 1.2 Životní cyklus požadavku

Požadavek prochází pěti stavy: Návrh → Schváleno → V realizaci → Otestováno → Hotovo. Z Návrhu nebo Schváleno může skončit také jako Zamítnuto. Pokud test odhalí chybu, vrací se z Otestováno zpět do V realizaci.

| Stav | Štítek v GitHubu | Význam | Sloupec Kanbanu |
| --- | --- | --- | --- |
| Návrh | `stav: návrh` | Požadavek je zapsán a čeká na posouzení. Může se ještě měnit. | Todo |
| Schváleno | `stav: schváleno` | Požadavek je odsouhlasen, má kritéria přijetí a je připraven k realizaci. | Todo |
| V realizaci | `stav: v realizaci` | Na požadavku se pracuje (úkol v Kanbanu je ve sloupci In Progress, existuje větev nebo commit). | In Progress |
| Otestováno | `stav: otestováno` | Kritéria přijetí (nebo způsob ověření) byla úspěšně ověřena testem. | In Progress |
| Hotovo | `stav: hotovo` | Požadavek je splněn a zdokumentován. V GitHubu je issue uzavřeno. | Done |
| Zamítnuto | `stav: zamítnuto` | Požadavek se nebude realizovat (issue se uzavře jako „not planned“). | Done (issue je uzavřeno) |

Pravidla:

- Stav se mění výměnou štítku `stav: …`. Issue má v každém okamžiku právě jeden stavový štítek.
- Při přechodu do stavu Hotovo se issue uzavře.
- Při prvním zápisu katalogu mají požadavky s prioritou Must stav Schváleno (jsou závazné pro první verzi), ostatní stav Návrh.

Úkoly v Kanbanu realizují požadavky takto (všechny jsou ve sloupci Todo):

| Úkol v Kanbanu | Realizuje požadavky |
| --- | --- |
| [#11 Implementace katalogu](https://github.com/koblij05/Koblishek/issues/11) | UR01, FR01, FR02 |
| [#12 Implementace personalizace](https://github.com/koblij05/Koblishek/issues/12) | BR02, UR02, FR03 |
| [#13 Implementace košíku](https://github.com/koblij05/Koblishek/issues/13) | UR03, FR04, FR05, FR06 |
| [#14 Implementace objednávky](https://github.com/koblij05/Koblishek/issues/14) | UR04, FR07 |
| [#15 Testování](https://github.com/koblij05/Koblishek/issues/15) | ověření kritérií přijetí, SR01 a NFR01–NFR04, NFR06 |
| [#16 Finalizace dokumentace](https://github.com/koblij05/Koblishek/issues/16) | dokumentace včetně tohoto dokumentu |

Úkoly #11–#14 pokrývají jádro e-shopu v prohlížeči. Pro serverovou část a napojení na externí systémy se do Kanbanu přidají další úkoly:

| Navržený úkol | Realizuje požadavky |
| --- | --- |
| Backend API, REST rozhraní a specifikace OpenAPI | SR02, SR03, NFR05, NFR08, NFR09 |
| Databáze PostgreSQL a zálohování | SR02, SR04 |
| Online platba (brána a webhook) | UR05, FR08 |
| E-mailová potvrzení | UR06, FR09 |
| Administrace nabídky a objednávek | UR07, FR10, FR11 |
| Nasazení (CI/CD) a monitoring dostupnosti | SR05, NFR07 |

### 1.3 Atributy a priority

Každý požadavek má tyto atributy:

| Atribut | Hodnoty | Realizace v GitHubu |
| --- | --- | --- |
| ID | prefix podle typu a pořadové číslo: BR01, UR01, FR01, SR01, NFR01 | začátek názvu issue („FR03 – Personalizace koblihy“) |
| Název | krátké pojmenování | název issue |
| Popis | obchodní důvod (BR), user story „Jako [role] chci [cíl], abych [přínos]“ (UR), „Systém musí umožnit …“ (FR), měřitelná věta (SR, NFR) | tělo issue, sekce „Popis“ |
| Typ | obchodní, uživatelský, funkční, systémový, nefunkční | štítek `typ: …` |
| Priorita | MoSCoW: Must, Should, Could, Won't | štítek `MoSCoW: …` |
| Stav | návrh, schváleno, v realizaci, otestováno, hotovo, zamítnuto | štítek `stav: …`, uzavření issue |
| Komponenta | Webová aplikace, Backend API, Katalog, Objednávky, Platby, Notifikace, Autentizace, Databáze, Celý systém | štítky `komponenta: …` (i více; vrstva API je součást Backend API) |
| Kritéria přijetí nebo způsob ověření | seznam kritérií (UR), měřitelná podmínka a způsob měření (FR, SR, NFR) | tělo issue, sekce „Kritéria přijetí / způsob ověření“ |
| Vazby | případy užití, třídy a rozhraní, související požadavky | tělo issue, sekce „Vazby“ |

ID se po přidělení nemění a nepoužívá se znovu.

Priorita podle MoSCoW se vztahuje k první produkční verzi v1.0:

| Priorita | Význam | Požadavky |
| --- | --- | --- |
| Must | bez toho není první verze použitelná | BR01, BR02, UR01–UR04, FR01–FR07, SR01–SR03, NFR01–NFR05, NFR08 (22) |
| Should | důležité, ale existuje náhradní řešení | UR05, UR06, FR08, FR09, SR04, SR05, NFR06, NFR07 (8) |
| Could | užitečné, uděláme, pokud zbude čas | UR07, FR10–FR12, NFR09 (5) |
| Won't | vědomě odloženo na pozdější verzi | seznam „Mimo rozsah“ v katalogu (5 položek) |

Zdůvodnění nejdůležitějších voleb a náhradních řešení:

- Online platba (UR05, FR08) je Should, protože existuje náhradní řešení: platba při převzetí mimo e-shop. Objednávky pak zůstávají ve stavu Nová, zákazník vidí potvrzení na stránce objednávky (UR04) a cukrárna je vyřizuje podle výpisu z databáze.
- E-mailová potvrzení (UR06, FR09) jsou Should, protože zákazník vidí potvrzení také na stránce objednávky (UR04) a cukrárna si nové objednávky vypíše z databáze. FR09 navazuje na FR08, protože e-maily se odesílají po přijetí platby.
- Správa nabídky a objednávek (UR07, FR10, FR11) je Could, protože nabídku a stavy lze v první verzi upravovat přímo v databázi.
- Našeptávání adresy (FR12) je Could: je to pohodlí, adresu lze vždy zadat ručně.
- Bezpečnost (NFR08) je Must i bez online platby: týká se šifrované komunikace, ochrany hesel administrátorů a osobních údajů zákazníků.

### 1.4 Nastavení nástroje

- **Štítky (25).** Štítek `požadavek` označuje položky katalogu. Dále je 5 štítků `typ: …`, 4 štítky `MoSCoW: …`, 6 štítků `stav: …` (včetně `stav: zamítnuto`) a 9 štítků `komponenta: …`. Každá skupina má vlastní barvu.
- **Formulář nového požadavku** [pozadavek.yml](../.github/ISSUE_TEMPLATE/pozadavek.yml) má povinná pole ID, typ, priorita, komponenta, popis a kritéria přijetí nebo způsob ověření, pole vazby je nepovinné. Formulář sám nastaví štítky `požadavek` a `stav: návrh`; štítky `typ: …`, `MoSCoW: …` a `komponenta: …` se přidají ručně podle zvolených hodnot.
- **Struktura issue.** Název má tvar „FR03 – Personalizace koblihy“. Tělo má sekce ID, Typ, Priorita (MoSCoW), Komponenta, Popis, Kritéria přijetí / způsob ověření a Vazby (případy užití, třídy a rozhraní, související požadavky, odkaz na dokumentaci). Kritéria přijetí uživatelských požadavků jsou zaškrtávací seznam, takže GitHub zobrazí postup (např. 2 ze 3).
- **Katalog.** Každý z 35 požadavků v [katalogu](#2-katalog-požadavků) je jedno issue se štítky podle svých atributů. Katalog v tomto dokumentu je export (tabulka) požadavků z GitHubu; při změně požadavku se upraví issue i katalog.
- **Přehledy.** Seznam se filtruje štítky: [všechny požadavky](https://github.com/koblij05/Koblishek/issues?q=label%3Apo%C5%BEadavek), [jen Must](https://github.com/koblij05/Koblishek/issues?q=label%3Apo%C5%BEadavek%20label%3A%22MoSCoW%3A%20Must%22), [funkční požadavky](https://github.com/koblij05/Koblishek/issues?q=label%3Apo%C5%BEadavek%20label%3A%22typ%3A%20funk%C4%8Dn%C3%AD%22), [komponenta Platby](https://github.com/koblij05/Koblishek/issues?q=label%3Apo%C5%BEadavek%20label%3A%22komponenta%3A%20platby%22), [stav Návrh](https://github.com/koblij05/Koblishek/issues?q=label%3Apo%C5%BEadavek%20label%3A%22stav%3A%20n%C3%A1vrh%22).
- **Kanban.** Issues se štítkem `požadavek` jsou v [GitHub Projectu](https://github.com/users/koblij05/projects/2) spolu s úkoly. Sloupce Todo, In Progress a Done odpovídají stavům podle tabulky v kapitole [1.2](#12-životní-cyklus-požadavku).
- **Přístup pro čtení.** Repozitář je veřejný, issues, Project i dokumentace jsou čitelné bez přihlášení.

## 2. Katalog požadavků

### Přehled

Katalog obsahuje 35 požadavků. Priorita je podle MoSCoW (Must / Should / Could), požadavky s prioritou Won't jsou uvedeny na konci katalogu.

| Typ | Prefix ID | Must | Should | Could | Celkem |
| --- | --- | --- | --- | --- | --- |
| Obchodní | BR | 2 | 0 | 0 | 2 |
| Uživatelský | UR | 4 | 2 | 1 | 7 |
| Funkční | FR | 7 | 2 | 3 | 12 |
| Systémový | SR | 3 | 2 | 0 | 5 |
| Nefunkční | NFR | 6 | 2 | 1 | 9 |
| Celkem | – | 22 | 8 | 5 | 35 |

### Všechny požadavky

| ID | Název | Typ | Priorita | Komponenta | Stav |
| --- | --- | --- | --- | --- | --- |
| BR01 | Online prodej koblih | Obchodní | Must | Celý systém | Schváleno |
| BR02 | Odlišení personalizací | Obchodní | Must | Webová aplikace, Katalog | Schváleno |
| UR01 | Prohlédnout si nabídku | Uživatelský | Must | Webová aplikace, Katalog | Schváleno |
| UR02 | Personalizovat koblihu | Uživatelský | Must | Webová aplikace, Katalog | Schváleno |
| UR03 | Spravovat obsah košíku | Uživatelský | Must | Webová aplikace | Schváleno |
| UR04 | Odeslat objednávku | Uživatelský | Must | Webová aplikace, Objednávky | Schváleno |
| UR05 | Zaplatit online | Uživatelský | Should | Webová aplikace, Platby, Objednávky | Návrh |
| UR06 | Dostat potvrzení e-mailem | Uživatelský | Should | Notifikace | Návrh |
| UR07 | Spravovat nabídku a objednávky | Uživatelský | Could | Webová aplikace, Autentizace, Katalog, Objednávky | Návrh |
| FR01 | Zobrazení nabídky koblih | Funkční | Must | Webová aplikace, Katalog | Schváleno |
| FR02 | Zobrazení detailu koblihy | Funkční | Must | Webová aplikace, Katalog | Schváleno |
| FR03 | Personalizace koblihy | Funkční | Must | Webová aplikace, Katalog | Schváleno |
| FR04 | Přidání do košíku | Funkční | Must | Webová aplikace | Schváleno |
| FR05 | Zobrazení košíku | Funkční | Must | Webová aplikace | Schváleno |
| FR06 | Odebrání z košíku | Funkční | Must | Webová aplikace | Schváleno |
| FR07 | Vytvoření objednávky | Funkční | Must | Webová aplikace, Objednávky, Katalog, Databáze | Schváleno |
| FR08 | Online platba objednávky | Funkční | Should | Webová aplikace, Platby, Objednávky | Návrh |
| FR09 | E-mailová potvrzení | Funkční | Should | Notifikace | Návrh |
| FR10 | Správa nabídky | Funkční | Could | Autentizace, Katalog, Webová aplikace | Návrh |
| FR11 | Správa stavů objednávek | Funkční | Could | Objednávky, Autentizace, Webová aplikace | Návrh |
| FR12 | Našeptávání adresy | Funkční | Could | Webová aplikace | Návrh |
| SR01 | Podporované prohlížeče a zařízení | Systémový | Must | Webová aplikace | Schváleno |
| SR02 | Technologické prostředí | Systémový | Must | Celý systém | Schváleno |
| SR03 | Rozhraní API a datové formáty | Systémový | Must | Backend API | Schváleno |
| SR04 | Zálohování a obnova | Systémový | Should | Databáze | Návrh |
| SR05 | Nasazení a konfigurace | Systémový | Should | Celý systém | Návrh |
| NFR01 | Jednoduché ovládání | Nefunkční | Must | Webová aplikace | Schváleno |
| NFR02 | Responzivní web | Nefunkční | Must | Webová aplikace | Schváleno |
| NFR03 | Běh v běžném prohlížeči | Nefunkční | Must | Webová aplikace | Schváleno |
| NFR04 | Čitelný design | Nefunkční | Must | Webová aplikace | Schváleno |
| NFR05 | Odezva API | Nefunkční | Must | Backend API | Schváleno |
| NFR06 | Rychlost načtení stránky | Nefunkční | Should | Webová aplikace | Návrh |
| NFR07 | Dostupnost | Nefunkční | Should | Celý systém | Návrh |
| NFR08 | Bezpečnost a ochrana údajů | Nefunkční | Must | Backend API, Platby, Autentizace | Schváleno |
| NFR09 | Kapacita | Nefunkční | Could | Backend API, Databáze | Návrh |

### Obchodní požadavky (BR)

| ID | Požadavek | Kritérium splnění |
| --- | --- | --- |
| BR01 | Cukrárna Koblishek musí umět prodávat koblihy online přes webový e-shop, aby oslovila zákazníky bez osobního kontaktu. | Zákazník dokáže bez návštěvy provozovny vybrat koblihy a odeslat objednávku (scénáře UC01–UC10 projdou bez chyby). |
| BR02 | E-shop musí umožnit zákazníkovi přizpůsobit každou koblihu podle chuti (náplň a poleva), aby se cukrárna odlišila od konkurence. | Každá objednaná kobliha nese zvolenou náplň a polevu (včetně voleb „bez náplně“ a „bez polevy“). |

### Uživatelské požadavky (UR)

Uživatelské požadavky jsou zapsány jako user stories „Jako [role] chci [cíl], abych [přínos]“ a mají kritéria přijetí.

#### UR01 – Prohlédnout si nabídku

> Jako zákazník chci vidět nabídku koblih s popisem a cenou, abych se mohl rozhodnout, co koupit.

- Priorita: Must · Komponenta: Webová aplikace, Katalog · Stav: Schváleno
- Vazby: UC01, UC02; FR01, FR02

Kritéria přijetí:

1. Nabídka zobrazí u každé koblihy název, popis a cenu.
2. Detail koblihy otevřu jedním kliknutím (klepnutím) z nabídky.
3. Je-li katalog prázdný, zobrazí se hlášení „Nabídka je prázdná“.

#### UR02 – Personalizovat koblihu

> Jako zákazník chci zvolit náplň a polevu koblihy, abych dostal koblihu přesně podle své chuti.

- Priorita: Must · Komponenta: Webová aplikace, Katalog · Stav: Schváleno
- Vazby: UC03, UC04; FR03, BR02

Kritéria přijetí:

1. Před vložením do košíku zvolím náplň i polevu; nabídnuta je i volba „bez náplně“ a „bez polevy“.
2. Zvolenou kombinaci vidím před vložením do košíku a mohu ji libovolněkrát změnit.
3. Personalizace nemění cenu koblihy.

#### UR03 – Spravovat obsah košíku

> Jako zákazník chci vkládat koblihy do košíku a odebírat je, abych si objednávku mohl před odesláním upravit a znal její celkovou cenu.

- Priorita: Must · Komponenta: Webová aplikace · Stav: Schváleno
- Vazby: UC04, UC05, UC06, UC10; FR04, FR05, FR06

Kritéria přijetí:

1. Souhrn košíku (počet položek a celková cena) se po přidání i po odebrání položky aktualizuje do 1 s.
2. Po odebrání položky se celková cena sníží přesně o cenu odebrané položky.
3. Prázdný košík zobrazí hlášení „Košík je prázdný“.

#### UR04 – Odeslat objednávku

> Jako zákazník chci odeslat objednávku se svým jménem, e-mailem a doručovací adresou, abych koblihy dostal domů a mohl dostat potvrzení.

- Priorita: Must · Komponenta: Webová aplikace, Objednávky · Stav: Schváleno
- Vazby: UC07, UC08, UC09; FR07

Kritéria přijetí:

1. Objednávku nelze odeslat s prázdným košíkem.
2. Bez jména, platného e-mailu nebo doručovací adresy se objednávka neodešle a u chybějícího nebo neplatného pole se zobrazí chybové hlášení.
3. Po odeslání (a případné platbě podle UR05) vidím potvrzení s číslem objednávky, položkami (včetně náplně a polevy) a celkovou cenou.
4. Po úspěšném odeslání je košík prázdný.

#### UR05 – Zaplatit online

> Jako zákazník chci zaplatit objednávku online kartou, abych nemusel platit při převzetí.

- Priorita: Should · Komponenta: Webová aplikace, Platby, Objednávky · Stav: Návrh
- Vazby: UC07; FR08, NFR08

Kritéria přijetí:

1. Po odeslání objednávky jsem přesměrován na platební stránku brány; údaje o kartě nezadávám v e-shopu.
2. Po úspěšné platbě je objednávka ve stavu „Zaplacena“ a do 30 s po návratu z brány vidím potvrzení.
3. Dokud brána platbu nepotvrdí, vidím hlášení „Čekáme na potvrzení platby“ a stránka se sama aktualizuje.
4. Při neúspěšné platbě mohu platbu zopakovat (nejvýše 3 pokusy) nebo objednávku zrušit; po třetím neúspěchu se objednávka zruší.

#### UR06 – Dostat potvrzení e-mailem

> Jako zákazník chci po zaplacení dostat potvrzení e-mailem, abych měl doklad o objednávce.

- Priorita: Should · Komponenta: Notifikace · Stav: Návrh
- Vazby: UC07, UC08; FR09

Kritéria přijetí:

1. Systém předá e-mail e-mailové službě do 2 minut od přijetí platby.
2. E-mail obsahuje číslo objednávky, položky (včetně náplně a polevy), celkovou cenu a doručovací adresu.

#### UR07 – Spravovat nabídku a objednávky

> Jako administrátor cukrárny chci upravovat nabídku koblih a sledovat stav objednávek, abych měl nabídku aktuální a objednávky vyřídil včas.

- Priorita: Could · Komponenta: Webová aplikace, Autentizace, Katalog, Objednávky · Stav: Návrh
- Vazby: UC11; FR10, FR11, NFR08

Kritéria přijetí:

1. Po přihlášení mohu přidat, upravit a skrýt koblihu (název, popis, cena); změna je v nabídce vidět do 5 s po uložení.
2. Vidím seznam objednávek s jejich stavem a mohu stav změnit jen povolenými přechody (viz stavový diagram objednávky).
3. Bez přihlášení se do správy nedostanu.

### Funkční požadavky (FR)

| ID | Požadavek | Způsob ověření | Vazby (UC, třída / rozhraní) |
| --- | --- | --- | --- |
| FR01 | Systém musí umožnit zobrazit nabídku koblih z katalogu – u každé koblihy název, popis a cenu. | Katalog s N koblihami zobrazí N položek; prázdný katalog zobrazí hlášení „Nabídka je prázdná“. | UC01; `Catalog.getDonuts()`, `GET /api/v1/donuts` |
| FR02 | Systém musí umožnit zobrazit detail vybrané koblihy; pro neexistující id zobrazí hlášení „Kobliha nebyla nalezena“. | Detail existující koblihy zobrazí název, popis a cenu; neexistující id zobrazí hlášení (API vrátí HTTP 404). | UC02; `Catalog.getDonut(id)`, `GET /api/v1/donuts/{id}` |
| FR03 | Systém musí umožnit zvolit pro koblihu náplň a polevu a zobrazit výsledek před vložením do košíku. | Po volbě náplně a polevy vznikne položka s oběma volbami; cena koblihy zůstane beze změny. | UC03; `CartItem.customize(filling, topping)`, `GET /api/v1/options` |
| FR04 | Systém musí umožnit přidat personalizovanou koblihu do košíku; každá položka košíku představuje jednu koblihu. | Po přidání obsahuje košík o jednu položku víc a celková cena vzroste o cenu koblihy. | UC04; `Cart.addItem(item)` |
| FR05 | Systém musí umožnit zobrazit položky košíku (kobliha, náplň, poleva, cena) a celkovou cenu a na každé stránce zobrazovat souhrn košíku. | Celková cena se rovná součtu cen položek; souhrn košíku se aktualizuje po každé změně košíku. | UC05, UC10; `Cart.getItems()`, `Cart.getTotal()` |
| FR06 | Systém musí umožnit odebrat položku z košíku a přepočítat celkovou cenu. | Po odebrání položka v košíku není a celková cena se sníží o její cenu. | UC06; `Cart.removeItem(id)` |
| FR07 | Systém musí umožnit vytvořit objednávku z neprázdného košíku se jménem, e-mailem a doručovací adresou zákazníka, uložit kopie položek a celkovou cenu (přepočtenou serverem z katalogu) a po vytvoření vyprázdnit košík. | Objednávka vznikne jen s neprázdným košíkem, jménem, platným e-mailem a adresou. Cena uložená v databázi odpovídá katalogu: požadavek odeslaný s hodnotou total 1 Kč vytvoří objednávku s cenou z katalogu. Po vytvoření je košík prázdný. | UC07, UC08, UC09; `Cart.createOrder(customerName, customerEmail, deliveryAddress)`, `POST /api/v1/orders`, `GET /api/v1/orders/{id}` |
| FR08 | Systém musí umožnit zaplatit objednávku online přes platební bránu (přesměrování na hostovanou platební stránku); výsledek platby systém přijme ze zabezpečeného webhooku a podle něj objednávku označí jako zaplacenou, nebo platbu jako neúspěšnou. | Po platbě PAID přejde objednávka ze stavu Nová do Zaplacena. Po platbě FAILED zůstane Nová (nejvýše 3 pokusy); po třetím neúspěchu, po zrušení zákazníkem nebo po 30 minutách od vytvoření bez zaplacení přejde do Zrušena. Webhook s neplatným podpisem je odmítnut (HTTP 401); webhook s jinou částkou nebo měnou, než je v objednávce, stav nemění a zapíše se do logu. Opakovaný webhook téže platby stav nemění a neodešle e-maily podruhé. Webhook PAID k již zrušené objednávce stav nemění, zapíše se do logu a vrácení peněz řeší cukrárna mimo systém. | UC07; `POST /api/v1/orders → redirectUrl`, `GET /api/v1/orders/{id}`, `POST /api/v1/orders/{id}/payments`, `POST /api/v1/orders/{id}/cancel`, `POST /api/v1/webhooks/payment` |
| FR09 | Systém musí umožnit po přijetí platby odeslat potvrzení zákazníkovi na e-mail zadaný v objednávce a oznámení o nové objednávce cukrárně. | Po přechodu objednávky do stavu Zaplacena jsou do 2 minut předány e-mailové službě dva e-maily (zákazník, cukrárna), každý právě jednou; při chybě SMTP se odeslání zopakuje nejvýše 3× s odstupem 1 minuty. | UC07, UC08; `SMTP` |
| FR10 | Systém musí umožnit přihlášenému administrátorovi přidat, upravit a skrýt (odebrat z nabídky) koblihu (název, popis, cena) a zobrazit všechny koblihy včetně skrytých. | Změna provedená administrátorem je v nabídce vidět do 5 s; skrytá kobliha se zákazníkům nezobrazí, administrátor ji ale vidí ve výpisu a může ji znovu zobrazit; neplatné údaje (chybí název nebo cena) se odmítnou. | UC11; `POST /api/v1/auth/login`, `GET /api/v1/admin/donuts`, `POST /api/v1/donuts`, `PUT /api/v1/donuts/{id}` |
| FR11 | Systém musí umožnit přihlášenému administrátorovi zobrazit objednávky a měnit jejich stav postupem Zaplacena → V přípravě → Doručována → Doručena. | Nepovolený přechod (např. Zaplacena → Doručena) je odmítnut (HTTP 409); čas poslední změny stavu se uloží u objednávky. | `GET /api/v1/orders`, `PATCH /api/v1/orders/{id}/status` |
| FR12 | Systém musí umožnit našeptávat doručovací adresu z externí adresní služby při psaní; zákazník může adresu vždy zadat i ručně. | Po zadání alespoň 3 znaků se zobrazí návrhy adres; při nedostupnosti adresní služby lze adresu zadat ručně a objednávku odeslat. | UC08; `Adresní API (REST/JSON)` |

FR11 nemá případ užití v UC diagramu – správa objednávek je nová funkce cílové architektury, zakreslená ve workflow objednávky v dráze Cukrárna.

### Systémové požadavky (SR)

| ID | Oblast | Požadavek | Způsob ověření |
| --- | --- | --- | --- |
| SR01 | Platformy | Webová aplikace musí fungovat v aktuální a předchozí hlavní verzi prohlížečů Chrome, Firefox, Edge a Safari na počítačích i v mobilních prohlížečích (Android, iOS). | Testovací matice: scénáře UC01–UC10 projdou ve všech uvedených prohlížečích. |
| SR02 | Technologie | Webová aplikace je statická (HTML5, CSS3, JavaScript ES2020+) a nevyžaduje žádné pluginy. Backend API běží na Node.js (aktuální verze LTS) a data jsou v relační databázi PostgreSQL (verze 16 a novější). | Aplikaci lze z čistého klonu repozitáře spustit podle návodu v README (doplní se s implementací backendu) na Node.js LTS a PostgreSQL 16 nebo novější. |
| SR03 | Rozhraní | Backend API poskytuje REST rozhraní verze /api/v1 přes HTTPS. Data mají formát JSON (UTF-8), rozhraní je popsáno specifikací OpenAPI 3 a chyby se vracejí standardními kódy HTTP s tělem {code, message}. | Každý koncový bod z tabulky rozhraní je popsán v souboru OpenAPI (openapi.yaml, bude součástí repozitáře); shodu kontraktu ověřují automatické testy. |
| SR04 | Provoz | Databáze se zálohuje denně a zálohy se uchovávají 14 dní. Cíl obnovy: ztráta dat nejvýše 24 hodin (RPO) a obnova do 2 hodin (RTO). | Obnova ze zálohy je vyzkoušena při prvním nasazení a poté jednou za čtvrtletí; výsledek se zaznamená. |
| SR05 | Nasazení | Aplikace se po sloučení do větve main (CI/CD) automaticky sestaví, otestuje a nasadí do prostředí test; do produkce se nasazuje po ručním schválení. Tajné údaje (klíče platební brány, přístup k SMTP a databázi) jsou v proměnných prostředí, ne v repozitáři. | Po sloučení do main proběhne build, testy a nasazení do testovacího prostředí bez ručního zásahu; nasazení do produkce se spustí až po schválení a proběhne stejným postupem; skenování tajných údajů (např. GitHub secret scanning) v repozitáři nic nenajde. |

### Nefunkční požadavky (NFR)

Nefunkční požadavky jsou formulovány měřitelně: každý obsahuje hodnotu, kterou lze změřit, a způsob ověření.

| ID | Kategorie | Požadavek | Způsob ověření |
| --- | --- | --- | --- |
| NFR01 | Použitelnost | Zákazník objedná jednu personalizovanou koblihu v nejvýše 8 krocích (výběr koblihy, volba náplně, volba polevy, přidání do košíku, otevření košíku, Objednat, vyplnění údajů, potvrzení); s online platbou (FR08) přibývá jeden krok na stránce brány. Nový uživatel to zvládne bez nápovědy do 5 minut. | Uživatelský test s alespoň 5 osobami; úspěšnost alespoň 80 % (4 z 5). |
| NFR02 | Responzivita | Rozvržení se přizpůsobí šířce okna od 360 px do 1920 px bez vodorovného posuvníku a ovládací prvky mají na dotykových zařízeních cílovou plochu alespoň 44 × 44 px. | Kontrola ve vývojářských nástrojích prohlížeče na šířkách 360, 768, 1280 a 1920 px; scénáře UC01–UC10 jdou dokončit na každé šířce. |
| NFR03 | Kompatibilita | Aplikace běží v běžném webovém prohlížeči bez instalace pluginů a rozšíření; 100 % testovacích scénářů UC01–UC10 projde ve všech prohlížečích z SR01. | Výsledek testovací matice SR01 × UC01–UC10 neobsahuje žádný neúspěšný scénář. |
| NFR04 | Čitelnost | Kontrast textu vůči pozadí je alespoň 4,5 : 1 (WCAG 2.1, úroveň AA), základní písmo má alespoň 16 px a skóre Accessibility v nástroji Lighthouse je alespoň 90. | Lighthouse (kategorie Accessibility, skóre alespoň 90) na stránkách nabídka, detail, košík a objednávka; kontrast a velikost písma se ověří ve vývojářských nástrojích prohlížeče (vypočtená velikost písma těla stránky alespoň 16 px, kontrast alespoň 4,5 : 1). |
| NFR05 | Výkon | Backend API odpoví na 95 % požadavků do 300 ms při 50 souběžných uživatelích. Výjimkou je vytvoření objednávky, které čeká na platební bránu: 95 % vytvoření objednávky skončí do 2 s. | Zátěžový test (např. k6 nebo autocannon) po dobu 5 minut při 50 souběžných uživatelích, platební brána je nahrazena simulátorem s odezvou 500 ms; 95. percentil do 300 ms, u vytvoření objednávky do 2 s. |
| NFR06 | Výkon | První zobrazení nabídky (Largest Contentful Paint) trvá nejvýše 2,5 s na emulovaném mobilním připojení 4G a stažená data stránky nepřesáhnou 1 MB. | Lighthouse (mobilní profil) na stránce s nabídkou. |
| NFR07 | Dostupnost | Dostupnost e-shopu je alespoň 99,5 % v každém období 30 dní (nejvýše 3 h 36 min výpadku), plánovaná údržba se do výpadku nezapočítává, pokud je oznámena 24 hodin předem. | Měření externí monitorovací službou s kontrolou každou minutu. |
| NFR08 | Bezpečnost | Komunikace prohlížeče a platební brány s backendem probíhá výhradně přes HTTPS (TLS 1.2 a vyšší), spojení backendu s databází a SMTP serverem je šifrováno TLS. E-shop nikdy nezpracovává ani neukládá údaje o platební kartě, hesla administrátorů ukládá jen jako hash (bcrypt nebo argon2), webhooky platební brány přijímá jen s platným podpisem HMAC-SHA256, po 5 neúspěšných přihlášeních v řadě zablokuje přihlašování administrátora na 15 minut a osobní údaje zákazníků nezapisuje do aplikačních logů. | Sken konfigurace TLS (např. SSL Labs, stupeň A nebo lepší); databázové schéma neobsahuje sloupec pro číslo karty a logy po testovací objednávce neobsahují jméno, e-mail ani adresu; webhook s chybným podpisem je odmítnut (HTTP 401); 6. chybné přihlášení v řadě je odmítnuto (HTTP 429). |
| NFR09 | Kapacita | Systém zvládne alespoň 200 objednávek za hodinu a odezva zůstane v mezích NFR05 (95 % požadavků do 300 ms, vytvoření objednávky do 2 s). | Zátěžový test: 200 simulovaných objednávek během 60 minut; limity odezvy z NFR05 (95. percentil 300 ms, vytvoření objednávky 2 s) jsou dodrženy. |

### Mimo rozsah (Won't)

V této verzi se nebude dělat:

- Registrace a přihlašování zákazníků (zákazník se identifikuje jen jménem, e-mailem a adresou v objednávce).
- Věrnostní program, slevové kódy a akční ceny.
- Více jazyků a více měn (e-shop je česky a v Kč).
- Nativní mobilní aplikace (stačí responzivní web).
- Vrácení peněz (refundace) a reklamace přes systém – řeší cukrárna mimo e-shop.

### Sledovatelnost: případy užití → požadavky

| Případ užití | Název | Požadavky |
| --- | --- | --- |
| UC01 | Zobrazit nabídku koblih | BR01, UR01, FR01 |
| UC02 | Zobrazit detail koblihy | BR01, UR01, FR02 |
| UC03 | Personalizovat koblihu | BR01, BR02, UR02, FR03 |
| UC04 | Přidat koblihu do košíku | BR01, UR02, UR03, FR04 |
| UC05 | Zobrazit košík | BR01, UR03, FR05 |
| UC06 | Odebrat položku z košíku | BR01, UR03, FR06 |
| UC07 | Vytvořit objednávku | BR01, UR04, UR05, UR06, FR07, FR08, FR09 |
| UC08 | Zadat doručovací údaje | BR01, UR04, UR06, FR07, FR09, FR12 |
| UC09 | Zobrazit potvrzení objednávky | BR01, UR04, FR07 |
| UC10 | Zobrazit souhrn košíku | BR01, UR03, FR05 |
| UC11 | Aktualizovat nabídku koblih | BR01, UR07, FR10 |

### Sledovatelnost: komponenty → požadavky

| Komponenta | Obchodní a uživatelské | Funkční | Systémové a nefunkční |
| --- | --- | --- | --- |
| Webová aplikace | BR02, UR01, UR02, UR03, UR04, UR05, UR07 | FR01, FR02, FR03, FR04, FR05, FR06, FR07, FR08, FR10, FR11, FR12 | SR01, NFR01, NFR02, NFR03, NFR04, NFR06 |
| Backend API | – | – | SR03, NFR05, NFR08, NFR09 |
| Katalog | BR02, UR01, UR02, UR07 | FR01, FR02, FR03, FR07, FR10 | – |
| Objednávky | UR04, UR05, UR07 | FR07, FR08, FR11 | – |
| Platby | UR05 | FR08 | NFR08 |
| Notifikace | UR06 | FR09 | – |
| Autentizace | UR07 | FR10, FR11 | NFR08 |
| Databáze | – | FR07 | SR04, NFR09 |
| Celý systém | BR01 | – | SR02, SR05, NFR07 |

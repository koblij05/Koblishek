# Architektura systému

Architektura e-shopu Koblishek vychází z Business Case v [README](../README.md#popis-problému) a realizuje [požadavky](requirements.md). Je popsána čtyřmi pohledy: procesním (workflow), pohledem na chování (action), komponentovým a integračním.

Obsah:

1. [Kontext](#1-kontext)
2. [Architektura systému](#2-architektura-systému)

## 1. Kontext

### 1.1 Aktéři a externí systémy

| Aktér nebo systém | Typ | Role | Komunikuje přes |
| --- | --- | --- | --- |
| Zákazník | osoba, primární aktér | vybírá, personalizuje a objednává koblihy, platí | HTTPS, Webová aplikace |
| Administrátor (cukrárna) | osoba, sekundární aktér | spravuje nabídku, vyřizuje objednávky a mění jejich stav | HTTPS, Webová aplikace (po přihlášení) |
| Platební brána | externí systém | přijímá platby kartou na hostované stránce a oznamuje výsledek platby | Platby API (REST, JSON), Webhook (JSON, HMAC) |
| E-mailová služba | externí systém | doručuje e-maily zákazníkům a cukrárně | SMTP (TLS) |
| Adresní služba | externí systém, volitelný | našeptává doručovací adresy | Adresní API (REST, JSON) |

### 1.2 Předpoklady návrhu

- Košík je v prohlížeči zákazníka (třída `Cart`), na server se odešle až hotová objednávka. Server cenám z prohlížeče nevěří a přepočítá je z katalogu (FR07).
- Účastník **Web** v sekvenčních diagramech v [README](../README.md#sequence-diagrams) odpovídá komponentě **Webová aplikace**.
- Diagramy zachycují celý systém včetně požadavků s prioritou Should a Could. Priorita MoSCoW určuje jen pořadí realizace, jádro e-shopu (Must) funguje i bez nich s náhradním řešením (viz [priority](requirements.md#13-atributy-a-priority)).
- Správa objednávek (FR11) nemá vlastní případ užití, je zakreslena ve workflow objednávky v dráze Cukrárna.

## 2. Architektura systému

### 2.1 Přehled pohledů

Architektura je popsána čtyřmi pohledy. Každý má diagram (UML nebo C4) a krátký komentář. Diagramy jsou ve formátu draw.io (editovatelné soubory `.drawio` ve složce [docs/uml](uml/)); v dokumentu jsou jejich SVG verze, které vznikly ze stejného modelu jako soubory `.drawio` a mají proto shodný obsah.

| Pohled | Diagram | Notace | Zdroj (draw.io) | Kapitola |
| --- | --- | --- | --- | --- |
| Workflow | Objednávka koblih od výběru po doručení; Správa nabídky koblih | UML Activity diagram s drahami (swimlanes) | [workflow-diagrams.drawio](uml/workflow-diagrams.drawio), 2 stránky | [2.2](#22-workflow-procesní-pohled) |
| Action | Objednávka s online platbou; Stav objednávky | UML Sequence diagram; UML State Machine diagram | [sequence-checkout.drawio](uml/sequence-checkout.drawio), [state-order.drawio](uml/state-order.drawio) | [2.3](#23-action-pohled-na-chování) |
| Komponentová architektura | Komponentový diagram | UML Component diagram | [component-diagram.drawio](uml/component-diagram.drawio) | [2.4](#24-komponentová-architektura) |
| Integrační architektura | Kontext systému; Kontejnery systému | C4 model, úroveň 1 a 2 | [c4-diagrams.drawio](uml/c4-diagrams.drawio), 2 stránky | [2.5](#25-integrační-architektura) |

Názvy komponent (Webová aplikace, Backend API s vrstvou API a moduly Katalog, Objednávky, Platby, Notifikace, Autentizace, Databáze), externích systémů (Platební brána, E-mailová služba, Adresní služba), stavů objednávky (Nová, Zaplacena, V přípravě, Doručována, Doručena, Zrušena) i identifikátory požadavků (UC, FR, NFR) jsou ve všech diagramech a v katalogu požadavků stejné. Přehled souladu je v kapitole [2.7](#27-soulad-business-case-diagramů-a-požadavků).

### 2.2 Workflow (procesní pohled)

#### 2.2.1 Objednávka koblih od výběru po doručení

![Workflow 1 – Objednávka koblih od výběru po doručení](uml/workflow-order.svg)

[Draw.io source](uml/workflow-diagrams.drawio) (stránka „Workflow 1 - Objednávka“)

**Co diagram ukazuje.** Celý proces od výběru koblihy po doručení jako UML Activity diagram se čtyřmi drahami (rolemi): **Zákazník**, **Platební brána** (externí systém), **E-shop** (webová aplikace a backend) a **Cukrárna** (administrátor). Před názvem každého kroku je jeho číslo z tabulky níže, pod názvem požadavek (FR) a případně případ užití (UC), který krok realizuje. U kroků, které mění objednávku, je uveden i její nový stav (např. „stav → Zaplacena“).

| Krok | Dráha | Činnost | UC · požadavek | Stav objednávky |
| --- | --- | --- | --- | --- |
| 1 | Zákazník | Vybrat koblihu a zvolit náplň a polevu | UC01–UC03 · FR01–FR03 | – |
| 2 | Zákazník | Přidat koblihu do košíku (souhrn košíku se aktualizuje) | UC04, UC10 · FR04, FR05 | – |
| 3 | Zákazník | Rozhodnutí „Další koblihu?“ (ano → zpět na krok 1) | – | – |
| 4 | Zákazník | Zkontrolovat košík a odebrat položky | UC05, UC06 · FR05, FR06 | – |
| 5 | Zákazník | Objednat: vyplnit jméno, e-mail a adresu, odeslat objednávku | UC07, UC08 · FR07, FR12 | – |
| 6 | E-shop | Rozhodnutí „Údaje platné?“ (ne → chybové hlášení, zpět na krok 5) | – | – |
| 7 | E-shop | Vytvořit objednávku a přepočítat cenu | UC07 · FR07 | Nová |
| 8 | E-shop | Vytvořit platbu v bráně a přesměrovat zákazníka na platební stránku | FR08 | Nová |
| 9 | Zákazník | Zadat platební údaje na stránce brány | FR08 | Nová |
| 10 | Platební brána | Zpracovat platbu a odeslat webhook | FR08 | Nová |
| 11 | Platební brána | Rozhodnutí „Platba úspěšná?“ | FR08 | Nová |
| 12 | E-shop | Platba úspěšná: označit objednávku jako zaplacenou, odeslat e-maily a zobrazit zákazníkovi potvrzení | UC09 · FR08, FR09 | Zaplacena |
| 13 | Zákazník | Platba neúspěšná (e-shop zvýší počet pokusů): rozhodnutí „Zkusit znovu? (max. 3 pokusy)“ (ano → zpět na krok 8, ne → krok 14) | FR08 | Nová |
| 14 | E-shop | Zrušit objednávku (zákazník nechce zkusit znovu, 3. neúspěch nebo 30 minut bez platby) | FR08 | Zrušena |
| 15 | Cukrárna | Přijmout objednávku a připravit koblihy | FR11 | V přípravě |
| 16 | Cukrárna | Předat objednávku k doručení | FR11 | Doručována |
| 17 | Cukrárna | Potvrdit doručení | FR11 | Doručena |

**Větvení.** Diagram obsahuje čtyři rozhodnutí:

- „3. Další koblihu?“ – zákazník se vrátí k výběru další koblihy, nebo pokračuje do košíku.
- „6. Údaje platné?“ – e-shop ověří, že košík není prázdný a že jsou vyplněné jméno, platný e-mail a adresa. Při chybě zobrazí hlášení a zákazník údaje opraví.
- „11. Platba úspěšná?“ – rozhoduje výsledek, který brána oznámí webhookem (PAID nebo FAILED).
- „13. Zkusit znovu? (max. 3 pokusy)“ – po neúspěšné platbě e-shop zvýší počet pokusů a zákazník na stránce objednávky buď zaplatí znovu, nebo objednávku zruší. Nová platba se zakládá v kroku 8 (nová adresa platební stránky). Po třetím neúspěchu, na přání zákazníka nebo po 30 minutách od vytvoření bez zaplacení e-shop objednávku zruší (krok 14). Čas 30 minut hlídá časovač, ve schématu je zahrnut do větve [ne] tohoto rozhodnutí.

**Stavy a konce procesu.** Objednávka prochází stavy Nová → Zaplacena → V přípravě → Doručována → Doručena, nebo skončí ve stavu Zrušena (podrobně [stavový diagram](#232-stavový-diagram-stav-objednávky)). Proces má dva konce: zrušení objednávky (dráha E-shop) a doručení (dráha Cukrárna).

**Vazba na activity diagramy.** Kroky UC01–UC06 jsou podrobně v [activity diagramech](../README.md#activity-diagrams) 1–3, UC07–UC09 v diagramu 4. Workflow je spojuje do jednoho procesu (UC01–UC10) a přidává platbu a vyřízení objednávky cukrárnou.

#### 2.2.2 Správa nabídky koblih

![Workflow 2 – Správa nabídky koblih (UC11)](uml/workflow-offer.svg)

[Draw.io source](uml/workflow-diagrams.drawio) (stránka „Workflow 2 - Správa nabídky“)

Proces administrátora (UC11, UR07, FR10) má dvě dráhy: **Administrátor (cukrárna)** a **E-shop (web + backend)**. Administrátor se přihlásí e-mailem a heslem, e-shop ověří přihlášení a vydá přístupový token (modul Autentizace, NFR08). Administrátor zvolí koblihu k úpravě ze seznamu všech koblih včetně skrytých (`GET /api/v1/admin/donuts`) nebo přidá novou, upraví její údaje (název, popis, cena) nebo ji skryje (případně znovu zobrazí) a uloží. E-shop údaje zkontroluje (rozhodnutí „Údaje platné?“): chybí-li název nebo cena, změnu odmítne a administrátor údaje opraví. Platné údaje se uloží do databáze (modul Katalog) a e-shop zobrazí aktualizovanou nabídku (UC01), takže změna je v nabídce vidět do 5 s po uložení.

Přihlášení s chybnými údaji e-shop odmítne (HTTP 401), po 5 neúspěšných pokusech v řadě přihlašování na 15 minut zablokuje (HTTP 429, NFR08). Správa stavů objednávek (FR11) je ve workflow 1 v dráze Cukrárna (kroky 15–17).

### 2.3 Action (pohled na chování)

Chování systému popisují dva diagramy. Sekvenční diagram ukazuje, kdo s kým a v jakém pořadí komunikuje při objednávce s platbou, stavový diagram ukazuje, jak se při tom mění stav objednávky.

#### 2.3.1 Sekvenční diagram: objednávka s online platbou

![Sekvenční diagram – Objednávka s online platbou](uml/sequence-checkout.svg)

[Draw.io source](uml/sequence-checkout.drawio)

Diagram zachycuje odeslání objednávky s online platbou (FR07, FR08, FR09). Účastníci jsou Zákazník, Webová aplikace, Backend API, Databáze, Platební brána a E-mailová služba. Zprávy jsou očíslovány (1)–(21), odpovědi jsou čárkované a blok `alt` rozlišuje úspěšnou (PAID) a neúspěšnou (FAILED) platbu.

| Zprávy | Co se děje | Poznámka |
| --- | --- | --- |
| (1) | Zákazník potvrdí objednávku ve Webové aplikaci. | Předpoklad: neprázdný košík, vyplněné jméno, e-mail a adresa (UC07, UC08). |
| (2) | Webová aplikace odešle `POST /api/v1/orders` s položkami, jménem, e-mailem a adresou. | Příklad těla zprávy je v kapitole [2.5.5](#255-příklady-zpráv). |
| (3)–(5) | Backend API načte z Databáze ceny koblih a přepočítá celkovou cenu. | Cena z prohlížeče se nepoužije (FR07). |
| (6)–(7) | Backend API uloží objednávku ve stavu Nová a dostane její id. | |
| (8)–(9) | Backend API založí platbu v Platební bráně (`POST /payments`), dostane `redirectUrl` a uloží záznam platby (tabulka `payments`, stav PENDING). | Je-li brána nedostupná, objednávka zůstane Nová a odpověď (10) nese `redirectUrl: null`; platbu lze založit znovu. |
| (10)–(11) | Backend API vrátí `201 {orderId, redirectUrl}` a Webová aplikace přesměruje zákazníka na platební stránku brány. | Volání (2)–(10) musí skončit do 2 s (NFR05). |
| (12) | Zákazník zadá údaje o kartě a zaplatí na stránce brány. | E-shop údaje o kartě nikdy nevidí (NFR08). |
| (13)–(14) | Brána odešle webhook `POST /api/v1/webhooks/payment` s výsledkem PAID nebo FAILED a Backend API ověří podpis HMAC. | Neplatný podpis: HTTP 401 a stav se nezmění. Částka a měna se porovnají s objednávkou. |
| (15)–(16) | Větev PAID: stav objednávky → Zaplacena a Notifikace odešle e-maily zákazníkovi a cukrárně přes SMTP. | E-maily se předají do 2 minut od přijetí platby, každý jen jednou (FR09). |
| (17) | Větev FAILED: platba se označí jako neúspěšná a zvýší se počet pokusů (`paymentAttempts`). | Po 3. neúspěšném pokusu stav → Zrušena. |
| (18)–(21) | Brána vrátí zákazníka na stránku objednávky, Webová aplikace načte stav (`GET /api/v1/orders/{id}`) a podle `paymentStatus` zobrazí potvrzení (PAID), hlášení „Čekáme na potvrzení platby“ (PENDING), nebo nabídne novou platbu (FAILED). | Nová platba: `POST /api/v1/orders/{id}/payments`. Při PENDING se dotaz opakuje každé 2 s, nejvýše 30 s (UR05); potom Webová aplikace nabídne ruční obnovení stránky. |

Důležité vlastnosti návrhu:

- Zdrojem pravdy o platbě je webhook (13), ne návrat zákazníka (18). Zákazník může okno zavřít nebo se vrátit dřív, než brána výsledek potvrdí. Stránka objednávky proto vždy čte stav z API (19)–(20) a podle `paymentStatus` rozliší čekání (PENDING), neúspěch (FAILED) a zaplacení (PAID).
- Zpracování webhooku je idempotentní: platba má v databázi jedinečné `external_id`, takže opakované doručení téhož výsledku stav nezmění a e-maily se neodešlou podruhé (odesílají se jen při přechodu do stavu Zaplacena).
- Webhook PAID, který dorazí k již zrušené objednávce (např. po výpadku API), stav nezmění: zapíše se do logu a vrácení peněz řeší cukrárna mimo systém. Platební stránka je platná jen do limitu 30 minut od vytvoření objednávky, takže k tomu dochází výjimečně.
- Cenu vždy přepočítá server (3)–(5), takže ji klient nemůže zfalšovat.
- Objednávka se zruší po 3. neúspěšném pokusu o platbu, na přání zákazníka nebo po 30 minutách od vytvoření bez zaplacení (viz stavový diagram níže).

#### 2.3.2 Stavový diagram: stav objednávky

![Stavový diagram – Stav objednávky](uml/state-order.svg)

[Draw.io source](uml/state-order.drawio)

Diagram popisuje životní cyklus objednávky (FR07, FR08, FR11). Textové kódy ve druhém řádku stavu jsou hodnoty pole `status` v API.

| Stav | Kód v API | Význam | Vstupní akce |
| --- | --- | --- | --- |
| Nová | `NEW` | objednávka je uložena a čeká na platbu (limit 30 minut od vytvoření) | – |
| Zaplacena | `PAID` | platba byla přijata (webhook PAID s platným podpisem) | odeslat e-maily (FR09) |
| V přípravě | `IN_PREPARATION` | cukrárna objednávku přijala a připravuje koblihy | – |
| Doručována | `OUT_FOR_DELIVERY` | objednávka byla předána k doručení | – |
| Doručena | `DELIVERED` | zákazník koblihy převzal, konečný stav | – |
| Zrušena | `CANCELLED` | objednávka se nebude realizovat, konečný stav | – |

| Přechod | Událost, podmínka a akce | Kdo ho vyvolá | Požadavek |
| --- | --- | --- | --- |
| začátek → Nová | odeslání objednávky, údaje jsou platné / uložit objednávku | zákazník | FR07 |
| Nová → Nová | platba selhala, pokusů je méně než 3 / zvýšit počet pokusů, nabídnout novou platbu | Platební brána (webhook FAILED) | FR08 |
| Nová → Zaplacena | webhook PAID s platným podpisem | Platební brána | FR08 |
| Nová → Zrušena | zákazník zrušil, nebo platba selhala potřetí, nebo uplynulo 30 minut od vytvoření | zákazník, Platební brána, časovač | FR08 |
| Zaplacena → V přípravě | přijmout objednávku | administrátor | FR11 |
| V přípravě → Doručována | předat k doručení | administrátor | FR11 |
| Doručována → Doručena | potvrdit doručení | administrátor | FR11 |

Pravidla:

- Nepovolený přechod (např. Zaplacena → Doručena) API odmítne s HTTP 409.
- Zaplacenou objednávku nelze zrušit, refundace jsou mimo rozsah (viz [Won't](requirements.md#mimo-rozsah-wont)).
- Webhook PAID, který dorazí k již zrušené objednávce (např. po výpadku API), stav nezmění. Událost se zapíše do logu a vrácení peněz řeší cukrárna mimo systém. Platební stránka brány je platná jen do uplynutí limitu 30 minut od vytvoření objednávky, takže k tomu dochází výjimečně.
- Stavy od Zaplacena dál vycházejí z online platby (FR08). Bez ní zůstávají objednávky ve stavu Nová a cukrárna je vyřizuje mimo systém, např. s platbou při převzetí (viz [priority](requirements.md#13-atributy-a-priority)).

### 2.4 Komponentová architektura

![Komponentový diagram – cílová architektura Koblishek](uml/component-diagram.svg)

[Draw.io source](uml/component-diagram.drawio)

Komponentový diagram rozděluje systém na logické moduly. Systém tvoří tři nasaditelné části: Webová aplikace, Backend API a Databáze. Backend API se uvnitř dělí na vrstvu API a pět modulů podle odpovědnosti: Autentizace, Katalog, Objednávky, Platby a Notifikace. Kroužek je vnější rozhraní (REST, webhook, Platby API, SMTP, Adresní API), čárkovaná šipka je závislost (komponenta rozhraní používá), vnitřní rozhraní mezi moduly (IAutentizace, IKatalog, …) jsou popsána štítky u šipek a šedé čárkované rámečky jsou externí systémy. Pod názvem komponenty jsou požadavky, které realizuje.

#### 2.4.1 Komponenty, odpovědnosti a rozhraní

| Komponenta | Odpovědnost | Poskytuje | Vyžaduje | Požadavky |
| --- | --- | --- | --- | --- |
| Webová aplikace | Uživatelské rozhraní v prohlížeči: nabídka, detail, personalizace, košík (třídy `Catalog`, `Cart`, `CartItem`, `Order`), formulář objednávky, přesměrování na platbu, stránka objednávky (zobrazí stav platby, při čekání se dotazuje každé 2 s, nejvýše 30 s) a administrace nabídky a objednávek | – (je klient) | REST /api/v1; Adresní API (volitelně) | FR01–FR08, FR10–FR12, SR01, NFR01–NFR04, NFR06 |
| Backend API | Samostatně nasaditelná serverová část (Node.js), která sdružuje moduly níže a zveřejňuje REST rozhraní | REST /api/v1, Webhook platby | SQL, Platby API, SMTP | SR03, NFR05, NFR08, NFR09 |
| API vrstva | Součást Backend API: směrování požadavků, validace vstupů, kontrola oprávnění (token administrátora), jednotný formát chyb `{code, message}`; předává volání modulům. Požadavky na ni se vedou pod komponentou Backend API | REST /api/v1, Webhook platby | IAutentizace, IKatalog, IObjednavky, IPlatby | viz Backend API |
| Autentizace | Přihlášení administrátora (e-mail a heslo), vydání a ověření přístupového tokenu; hesla se ukládají jen jako hash, po 5 neúspěšných přihlášeních v řadě se přihlašování na 15 minut zablokuje | IAutentizace | SQL (tabulka `admins`) | FR10, FR11, NFR08 |
| Katalog | Čtení nabídky (koblihy, náplně, poleva) a její správa administrátorem (přidat, upravit, skrýt); zdroj cen pro přepočet objednávky | IKatalog | SQL (`donuts`, `options`) | FR01–FR03, FR07, FR10 |
| Objednávky | Vytvoření objednávky (validace, přepočet ceny z Katalogu, uložení kopií položek), řízení stavů s kontrolou povolených přechodů, evidence pokusů o platbu, zpracování ověřeného výsledku platby (kontrola částky a měny, idempotence podle `external_id`), časovač (plánovaná úloha každou minutu), který zruší objednávky ve stavu Nová starší než 30 minut | IObjednavky | IKatalog, IPlatby, INotifikace, SQL (`orders`, `order_items`, `payments`) | FR07, FR08, FR11 |
| Platby | Založení platby v bráně (s časem vypršení shodným s limitem objednávky), ověření podpisu webhooku (HMAC-SHA256) a převod jeho obsahu na událost platby; sama data neukládá, výsledek ověřeného webhooku předá API vrstva modulu Objednávky | IPlatby | Platby API | FR08, NFR08 |
| Notifikace | Sestavení a odeslání e-mailů (potvrzení zákazníkovi, oznámení cukrárně) přes SMTP; při chybě SMTP odeslání zopakuje (nejvýše 3× s odstupem 1 minuty) a chybu zapíše do logu. Spouští se jen při přechodu do stavu Zaplacena, takže e-maily neodcházejí podruhé | INotifikace | SMTP | FR09 |
| Databáze | PostgreSQL: trvalé uložení nabídky, objednávek, plateb a administrátorů | SQL | – | FR07, SR04, NFR09 |
| Platební brána (externí) | Přijímá platby kartou na hostované platební stránce a oznamuje výsledek platby | Platby API | Webhook platby | FR08 |
| E-mailová služba (externí) | Doručuje e-maily zákazníkům a cukrárně | SMTP | – | FR09 |
| Adresní služba (externí, volitelná) | Našeptává doručovací adresy | Adresní API | – | FR12 |

Pravidla závislostí:

- Webová aplikace volá jen Backend API (a volitelně Adresní službu). Do databáze ani do platební brány nevolá přímo.
- Do databáze přistupují jen moduly Autentizace, Katalog a Objednávky.
- Každý externí systém má jediného klienta: Platební bránu obsluhuje jen modul Platby, e-mailovou službu jen Notifikace a adresní službu jen Webová aplikace. Výměna dodavatele se tak dotkne jedné komponenty.
- Tajné údaje (klíč brány, přístup k SMTP a databázi) jsou v proměnných prostředí, ne v repozitáři (SR05).

#### 2.4.2 Rozhraní mezi komponentami

| Rozhraní | Druh | Poskytuje | Používá | Obsah |
| --- | --- | --- | --- | --- |
| REST /api/v1 | vnější, REST, JSON, HTTPS | API vrstva | Webová aplikace | koncové body z kapitoly [2.5.4](#254-rozhraní-rest-api) |
| Webhook platby | vnější, HTTPS, JSON, HMAC | API vrstva | Platební brána | oznámení o výsledku platby (PAID nebo FAILED) |
| Platby API | vnější, REST, JSON, HTTPS | Platební brána | Platby | založení platby, adresa platební stránky |
| SMTP | vnější, SMTP, TLS | E-mailová služba | Notifikace | odeslání e-mailu |
| Adresní API | vnější, REST, JSON, HTTPS | Adresní služba | Webová aplikace | návrhy adres |
| SQL | datové, PostgreSQL, TLS | Databáze | Autentizace, Katalog, Objednávky | čtení a zápis dat |
| IAutentizace | vnitřní | Autentizace | API vrstva | přihlášení, ověření tokenu |
| IKatalog | vnitřní | Katalog | API vrstva, Objednávky | čtení a správa nabídky, ceny koblih |
| IObjednavky | vnitřní | Objednávky | API vrstva | vytvoření objednávky, zpracování výsledku platby, změna stavu, zrušení |
| IPlatby | vnitřní | Platby | API vrstva, Objednávky | založení platby, ověření podpisu webhooku a jeho převod na událost platby |
| INotifikace | vnitřní | Notifikace | Objednávky | odeslání potvrzení zákazníkovi a cukrárně |

#### 2.4.3 Datový model databáze

| Tabulka | Obsah | Klíčové sloupce |
| --- | --- | --- |
| `donuts` | koblihy v nabídce | `id`, `name`, `description`, `price`, `visible` |
| `options` | náplně a polevy | `id`, `kind` (náplň nebo poleva), `name` |
| `orders` | objednávky | `id` (UUID), `number`, `customer_name`, `customer_email`, `delivery_address`, `total`, `status`, `created_at`, `status_changed_at` |
| `order_items` | kopie položek objednávky | `id`, `order_id`, `donut_id`, `donut_name`, `price`, `filling`, `topping` |
| `payments` | pokusy o platbu (jeden záznam na pokus) | `id`, `order_id`, `external_id` (jedinečné, id platby v bráně), `status` (PENDING, PAID, FAILED), `created_at`, `finished_at` |
| `admins` | administrátoři | `id`, `email`, `password_hash`, `failed_logins`, `locked_until` |

Počet pokusů o platbu (`paymentAttempts` v API) je počet záznamů v `payments` se stavem FAILED, po třetím se objednávka zruší. Stav platby (`paymentStatus`) je stav posledního záznamu, nebo `NONE`, pokud platba ještě nevznikla. Limit 30 minut se počítá od `created_at` objednávky.

#### 2.4.4 Vazba na class diagram

Třídy z [class diagramu](classes.md) tvoří logiku Webové aplikace. Server je doplňuje o trvalé uložení a o dodání dat:

| Třída | Kde běží | Napojení na API a databázi |
| --- | --- | --- |
| `Catalog` | Webová aplikace | `getDonuts()` načte `GET /api/v1/donuts`, `getDonut(id)` načte `GET /api/v1/donuts/{id}`; na serveru je obsluhuje modul Katalog (tabulka `donuts`) |
| `Donut` | Webová aplikace (data z API) | tabulka `donuts` |
| `CartItem` | Webová aplikace | `customize(filling, topping)` nabízí volby z `GET /api/v1/options` (tabulka `options`) |
| `Cart` | Webová aplikace (v prohlížeči) | `createOrder(customerName, customerEmail, deliveryAddress)` odešle `POST /api/v1/orders` |
| `Order` | Webová aplikace (potvrzení) a Databáze | `GET /api/v1/orders/{id}`; tabulky `orders` a `order_items`. Atribut `id` (číslo objednávky) odpovídá sloupci `orders.number`, UUID `orders.id` je jen identifikátor v API. Stav objednávky a platby eviduje jen server (tabulky `orders`, `payments`) |

### 2.5 Integrační architektura

Integrační architektura ukazuje, s kým systém komunikuje, kterým směrem tečou data a jakým protokolem a formátem. Používá model C4: úroveň 1 (kontext) a úroveň 2 (kontejnery). Šipka míří od toho, kdo komunikaci iniciuje, je popsána účelem a v hranatých závorkách protokolem a formátem dat.

#### 2.5.1 C4 úroveň 1: kontext systému

![C4 úroveň 1 – Kontext systému Koblishek](uml/c4-context.svg)

[Draw.io source](uml/c4-diagrams.drawio) (stránka „C4 - Kontext“)

Systém Koblishek e-shop je zde jeden celek. Používají ho dvě osoby: zákazník (prohlíží, personalizuje a objednává) a administrátor cukrárny (spravuje nabídku a objednávky), oba přes HTTPS. Systém komunikuje se třemi externími systémy:

- **Platební brána:** e-shop u ní zakládá platbu (REST, JSON) a brána oznamuje výsledek webhookem (JSON, podpis HMAC). Zákazník platí přímo na stránce brány.
- **E-mailová služba:** e-shop jí předává e-maily přes SMTP (TLS) a ona je doručí zákazníkovi (potvrzení objednávky) a cukrárně (oznámení o nové objednávce).
- **Adresní služba:** volitelně našeptává adresy (REST, JSON).

#### 2.5.2 C4 úroveň 2: kontejnery systému

![C4 úroveň 2 – Kontejnery systému Koblishek](uml/c4-container.svg)

[Draw.io source](uml/c4-diagrams.drawio) (stránka „C4 - Kontejnery“)

Systém se skládá ze tří samostatně nasaditelných kontejnerů: **Webová aplikace** (HTML, CSS, JavaScript v prohlížeči), **Backend API** (Node.js, REST `/api/v1`) a **Databáze** (PostgreSQL). Webová aplikace volá Backend API (REST, JSON, HTTPS), Backend API čte a zapisuje do databáze (SQL, TLS) a komunikuje s platební bránou a e-mailovou službou. Adresní službu volá přímo Webová aplikace. Zákazník platí přímo na hostované stránce brány, takže údaje o kartě e-shop nikdy neuvidí (NFR08). Vnitřní moduly Backend API jsou v komponentovém diagramu.

#### 2.5.3 Integrace: směr, protokoly a formáty

| Integrace (směr toku dat) | Protokol | Formát dat | Zabezpečení | Při výpadku | Požadavky |
| --- | --- | --- | --- | --- | --- |
| Zákazník, Administrátor → Webová aplikace | HTTPS | HTML, CSS, JavaScript | TLS 1.2 a vyšší | – | SR01, NFR03, NFR08 |
| Webová aplikace → Backend API | REST přes HTTPS, cesta `/api/v1` | JSON (UTF-8), chyby `{code, message}` | TLS 1.2 a vyšší; koncové body administrátora vyžadují přístupový token | Webová aplikace zobrazí chybové hlášení, košík zůstane v prohlížeči | SR03, NFR05, NFR08 |
| Backend API ↔ Databáze | SQL (protokol PostgreSQL) | relační data | TLS, účet s minimálními oprávněními, databáze není dostupná z internetu | API odpoví HTTP 503 | SR02, SR04 |
| Backend API → Platební brána (založení platby) | REST přes HTTPS (`POST /payments`) | JSON | klíč brány v proměnné prostředí | objednávka zůstane Nová, `POST /orders` odpoví `201` s `redirectUrl: null` a platbu lze založit znovu (`POST /orders/{id}/payments`, při opakované chybě HTTP 502) | FR08, SR05 |
| Platební brána → Backend API (webhook) | HTTPS (`POST /api/v1/webhooks/payment`) | JSON | podpis HMAC-SHA256, neplatný podpis → HTTP 401; kontrola částky a měny; zpracování je idempotentní (jedinečné `external_id` platby) | brána doručení opakuje podle svých pravidel; bez platby do 30 minut od vytvoření se objednávka zruší | FR08, NFR08 |
| Zákazník → Platební brána (platební stránka) | HTTPS, přesměrování prohlížeče | HTML stránka brány | údaje o kartě zadává zákazník jen na stránce brány | zákazník se vrátí na stránku objednávky a může platbu zopakovat | FR08, NFR08 |
| Backend API → E-mailová služba → Zákazník, Administrátor | SMTP přes TLS | e-mail (UTF-8) | přístup k SMTP v proměnných prostředí | objednávka zůstane Zaplacena, chyba se zapíše do logu bez osobních údajů a odeslání se zopakuje (nejvýše 3× s odstupem 1 minuty) | FR09, NFR08 |
| Webová aplikace → Adresní služba | REST přes HTTPS | JSON | posílá se jen rozepsaný text adresy (bez jména a e-mailu), klíč služby je omezen na doménu e-shopu | adresu lze zadat ručně | FR12 |

#### 2.5.4 Rozhraní REST API

Rozhraní Backend API má být popsáno specifikací OpenAPI 3 (SR03; soubor `openapi.yaml` vznikne při implementaci) a každý koncový bod z tabulky v něm musí být. Identifikátor objednávky `id` je náhodné UUID, takže cizí objednávku nelze uhodnout, a odpověď `GET /api/v1/orders/{id}` neobsahuje osobní údaje (jméno, e-mail, adresu). Pro zákazníka a cukrárnu slouží samostatné číslo objednávky `number`. Chyby se vracejí standardními kódy HTTP s tělem `{code, message}`.

| Metoda a cesta | Účel | Přístup | Odpovědi | Požadavek |
| --- | --- | --- | --- | --- |
| `GET /api/v1/donuts` | seznam koblih v nabídce (skryté se nevracejí) | veřejný | 200 | FR01 |
| `GET /api/v1/donuts/{id}` | detail koblihy (skrytou koblihu veřejnosti nevrací) | veřejný | 200, 404 | FR02 |
| `GET /api/v1/options` | náplně a polevy | veřejný | 200 | FR03 |
| `POST /api/v1/orders` | vytvoří objednávku (Nová), přepočítá cenu a založí platbu; vrací `orderId`, `number`, `total`, `paymentStatus` a `redirectUrl` (při nedostupné bráně `null`) | veřejný | 201, 400 | FR07, FR08 |
| `GET /api/v1/orders/{id}` | stav a obsah objednávky: `status`, `paymentStatus`, `paymentAttempts`, `items`, `total` | veřejný, `id` je náhodné UUID | 200, 404 | FR07, FR08 |
| `POST /api/v1/orders/{id}/payments` | založí novou platbu (po neúspěchu, nebo když brána nebyla dostupná; nejvýše 3 pokusy); vrací `redirectUrl` | veřejný | 201, 404, 409, 502 | FR08 |
| `POST /api/v1/orders/{id}/cancel` | zruší objednávku ve stavu Nová | veřejný | 200, 404, 409 | FR08 |
| `POST /api/v1/webhooks/payment` | přijme výsledek platby z brány | podpis HMAC-SHA256 | 200, 400, 401 | FR08 |
| `POST /api/v1/auth/login` | přihlásí administrátora a vydá přístupový token | veřejný | 200, 401, 429 | FR10 |
| `GET /api/v1/admin/donuts` | seznam všech koblih včetně skrytých | administrátor | 200, 401 | FR10 |
| `POST /api/v1/donuts` | přidá koblihu | administrátor | 201, 400, 401 | FR10 |
| `PUT /api/v1/donuts/{id}` | upraví, skryje nebo znovu zobrazí koblihu | administrátor | 200, 400, 401, 404 | FR10 |
| `GET /api/v1/orders` | seznam objednávek se stavem | administrátor | 200, 401 | FR11 |
| `PATCH /api/v1/orders/{id}/status` | změní stav objednávky povoleným přechodem | administrátor | 200, 400, 401, 404, 409 | FR11 |

Koncové body administrátora vyžadují hlavičku `Authorization: Bearer <token>`, jinak odpoví HTTP 401. Kterýkoli koncový bod může odpovědět HTTP 503, je-li nedostupná databáze, a HTTP 500 při neočekávané chybě. Webhook odpoví 200 i na výsledek, který už byl zpracován, nebo na platbu zrušené objednávky (brána tak doručení neopakuje); HTTP 400 vrací při chybné zprávě, neznámé referenci nebo nesprávné částce či měně.

#### 2.5.5 Příklady zpráv

Příklady jsou ilustrativní (ceny v Kč). Tvar zpráv brány závisí na zvolené bráně.

Objednávka: `POST /api/v1/orders` (Webová aplikace → Backend API). Hodnotu `total` zobrazenou v prohlížeči server ignoruje a cenu přepočítá z katalogu (FR07):

```json
{
  "customerName": "Jana Nováková",
  "customerEmail": "jana@example.com",
  "deliveryAddress": "Dlouhá 12, 370 01 České Budějovice",
  "items": [
    { "donutId": 3, "filling": "malinový džem", "topping": "čokoláda" },
    { "donutId": 1, "filling": "bez náplně", "topping": "bez polevy" }
  ],
  "total": 94
}
```

Odpověď `201` (Backend API → Webová aplikace). Cenu v `total` spočítal server z katalogu. Je-li platební brána nedostupná, je `paymentStatus` rovno `NONE` a `redirectUrl` je `null`:

```json
{
  "orderId": "7c1f0a52-3e0b-4c53-9a6e-2d1b8f4e9a10",
  "number": 1042,
  "status": "NEW",
  "paymentStatus": "PENDING",
  "total": 94,
  "redirectUrl": "https://platebni-brana.example/pay/pay_81f3"
}
```

Založení platby: `POST /payments` (Backend API → Platební brána). Platba vyprší ve stejný okamžik jako limit objednávky, tedy 30 minut od jejího vytvoření:

```json
{
  "reference": "7c1f0a52-3e0b-4c53-9a6e-2d1b8f4e9a10",
  "amount": 94,
  "currency": "CZK",
  "returnUrl": "https://koblishek.example/objednavka/7c1f0a52-3e0b-4c53-9a6e-2d1b8f4e9a10",
  "notifyUrl": "https://koblishek.example/api/v1/webhooks/payment",
  "expiresAt": "2026-12-14T10:30:00Z"
}
```

Webhook (Platební brána → Backend API). Hlavička `X-Signature` obsahuje HMAC-SHA256 těla zprávy, spočtený klíčem sdíleným s bránou:

```text
POST /api/v1/webhooks/payment
Content-Type: application/json
X-Signature: sha256=<HMAC-SHA256 těla zprávy>

{ "paymentId": "pay_81f3", "reference": "7c1f0a52-3e0b-4c53-9a6e-2d1b8f4e9a10", "result": "PAID", "amount": 94, "currency": "CZK" }
```

Stav objednávky: `GET /api/v1/orders/{id}` (Webová aplikace → Backend API), odpověď `200` po jednom neúspěšném pokusu o platbu:

```json
{
  "orderId": "7c1f0a52-3e0b-4c53-9a6e-2d1b8f4e9a10",
  "number": 1042,
  "status": "NEW",
  "paymentStatus": "FAILED",
  "paymentAttempts": 1,
  "items": [
    { "donutName": "Malinová", "filling": "malinový džem", "topping": "čokoláda", "price": 52 },
    { "donutName": "Klasik", "filling": "bez náplně", "topping": "bez polevy", "price": 42 }
  ],
  "total": 94
}
```

Chyba (HTTP 409, nepovolený přechod stavu):

```json
{ "code": "INVALID_STATE_TRANSITION", "message": "Přechod Zaplacena → Doručena není povolen." }
```

### 2.6 Architektonická rozhodnutí

| Rozhodnutí | Důvod | Důsledek |
| --- | --- | --- |
| Košík zůstává v prohlížeči, na server se odešle až hotová objednávka | zákazník se nepřihlašuje, není co synchronizovat; logiku košíku nesou třídy `Cart` a `CartItem` z class diagramu | server nesmí věřit cenám z klienta |
| Cenu vždy přepočítá server z katalogu | cenu v prohlížeči lze upravit | přepočet je součástí vytvoření objednávky, které musí skončit do 2 s (NFR05) |
| Platba probíhá na hostované stránce platební brány | e-shop nezpracovává ani neukládá údaje o kartě, tím se zmenšuje rozsah bezpečnostních požadavků (NFR08) | zákazník e-shop opouští a vrací se zpět (zprávy (11) a (18)) |
| Výsledek platby přijímá webhook, ne návrat zákazníka | zákazník může okno zavřít nebo se vrátit dřív, než brána výsledek potvrdí; webhook je podepsaný a idempotentní | stránka objednávky čte stav z API a rozlišuje čekání, neúspěch a zaplacení (`paymentStatus`) |
| Backend API je jedna nasaditelná část s moduly (modulární monolit) | projekt vyvíjí jeden vývojář a provoz je malý (NFR09: 200 objednávek za hodinu); mikroslužby by přidaly režii bez přínosu | moduly komunikují jen přes rozhraní (IKatalog, IPlatby, …), takže je lze později oddělit |
| Data jsou v relační databázi PostgreSQL | objednávky mají pevnou strukturu s vazbami (objednávka a její položky) a změna stavu potřebuje transakci | SR02, SR04 |
| REST a JSON, verze v cestě `/api/v1` | jednoduché a běžné, popsatelné specifikací OpenAPI; verze v cestě umožní později změnit rozhraní bez rozbití klienta | SR03 |
| Platby se evidují po pokusech (tabulka `payments`) | webhook se musí přiřadit ke konkrétnímu pokusu a zpracovat jen jednou; objednávka může mít až 3 pokusy | další tabulka; opožděný webhook staršího pokusu stav objednávky neovlivní |
| Vytvoření objednávky a založení platby jsou oddělené kroky | nedostupná brána nesmí způsobit ztrátu objednávky ani duplicitní objednávku při opakovaném odeslání | `POST /orders` vrací 201 i bez `redirectUrl`, platbu lze založit znovu přes `POST /orders/{id}/payments` |
| E-maily odesílá externí e-mailová služba přes SMTP | doručitelnost e-mailů je mimo možnosti projektu | nedostupná služba neblokuje objednávku |
| Adresní služba je volitelná | je to pohodlí, ne nutnost (FR12 je Could); při výpadku se adresa zadá ručně | Webová aplikace musí fungovat i bez ní |

### 2.7 Soulad Business Case, diagramů a požadavků

Následující tabulka ukazuje, že každá věta [Business Case](../README.md#popis-problému) je zakreslena v diagramech a má své požadavky. Čísla kroků workflow odpovídají číslům před názvy kroků v diagramu a v tabulce v kapitole [2.2.1](#221-objednávka-koblih-od-výběru-po-doručení).

| Z Business Case | Workflow | Action | Komponenty | Integrace | Požadavky |
| --- | --- | --- | --- | --- | --- |
| „prodávat koblihy online“, „bez osobního kontaktu … a bez ruční evidence“ | 1: celý proces (kroky 1–17) | sekvenční, stavový | Webová aplikace, Backend API, Databáze | HTTPS, REST /api/v1, SQL | BR01, UR04, FR07, SR02, NFR07 |
| „odlišit se … zvolit náplň a polevu“ | 1: krok 1 | – | Webová aplikace, Katalog | REST /api/v1, SQL | BR02, UR02, FR03 |
| „zákazník si prohlédne nabídku“ | 1: krok 1 | – | Webová aplikace, Katalog | REST /api/v1, SQL | UR01, FR01, FR02 |
| „vloží ji do košíku“ | 1: kroky 2–4 | – | Webová aplikace | – (košík je v prohlížeči) | UR03, FR04–FR06 |
| „odešle objednávku se jménem, e-mailem a doručovací adresou, kterou mu na přání napoví externí adresní služba“ | 1: kroky 5–8 | sekvenční (1)–(11), stav Nová | Webová aplikace, Objednávky, Katalog, Databáze | REST /api/v1, SQL; Adresní API | UR04, FR07, FR12 |
| „Zaplatit může online kartou na stránce externí platební brány“ | 1: kroky 8–11 a 13–14 | sekvenční (8)–(21), stavy Zaplacena a Zrušena | Webová aplikace, Platby, Objednávky | Platby API, Webhook | UR05, FR08, NFR08 |
| „o zaplacené objednávce dostane e-mail“ | 1: krok 12 | sekvenční (15)–(16), stav Zaplacena | Notifikace | SMTP | UR06, FR09 |
| „cukrárna ji vyřídí a doručí“ | 1: kroky 15–17 | stavy V přípravě, Doručována, Doručena | Objednávky, Autentizace | REST /api/v1 (administrátor) | UR07, FR11 |
| „Majitel cukrárny (administrátor) spravuje nabídku a stavy objednávek“ | 2; 1: kroky 15–17 | stavy od Zaplacena | Katalog, Objednávky, Autentizace | REST /api/v1 (administrátor) | UR07, FR10, FR11 |
| „běží v běžném prohlížeči na počítači i na mobilu“ | – | – | Webová aplikace | HTTPS | SR01, NFR01–NFR04, NFR06 |
| „sama nezpracovává údaje o platebních kartách“ | 1: kroky 8–9 | sekvenční (11)–(12) | Platby, Backend API | Platby API, Webhook | NFR08 |

Stejné prvky mají ve všech diagramech stejný název. Dráha **E-shop (web + backend)** ve workflow odpovídá Webové aplikaci, Backend API a Databázi dohromady.

| Prvek | Workflow | Sekvenční | Komponentový | C4 kontext | C4 kontejnery |
| --- | --- | --- | --- | --- | --- |
| Zákazník | dráha (workflow 1) | účastník | – (mimo systém) | osoba | osoba |
| Administrátor | dráha Cukrárna (workflow 1), dráha Administrátor (workflow 2) | – | – | osoba | osoba |
| Webová aplikace | dráha E-shop | účastník | komponenta | uvnitř systému | kontejner |
| Backend API | dráha E-shop | účastník | komponenta (vrstva API a moduly Katalog, Objednávky, Platby, Notifikace, Autentizace) | uvnitř systému | kontejner |
| Databáze | dráha E-shop | účastník | komponenta | uvnitř systému | kontejner |
| Platební brána | dráha (workflow 1) | účastník | externí systém | externí systém | externí systém |
| E-mailová služba | krok 12 (odeslat e-maily) v dráze E-shop | účastník | externí systém | externí systém | externí systém |
| Adresní služba | označení FR12 u kroku 5 (volitelné našeptávání), bez vlastní dráhy | – | externí systém | externí systém | externí systém |

Každý funkční požadavek je zakreslen v procesním diagramu (workflow) nebo v diagramu chování (sekvenční, stavový) a v komponentovém diagramu u komponenty, která ho realizuje:

| Požadavek | Název | Workflow | Action | Komponenty |
| --- | --- | --- | --- | --- |
| FR01 | Zobrazení nabídky koblih | 1 | – | Webová aplikace, Katalog |
| FR02 | Zobrazení detailu koblihy | 1 | – | Webová aplikace, Katalog |
| FR03 | Personalizace koblihy | 1 | – | Webová aplikace, Katalog |
| FR04 | Přidání do košíku | 1 | – | Webová aplikace |
| FR05 | Zobrazení košíku | 1 | – | Webová aplikace |
| FR06 | Odebrání z košíku | 1 | – | Webová aplikace |
| FR07 | Vytvoření objednávky | 1 | sekvenční, stavový | Webová aplikace, Objednávky, Katalog, Databáze |
| FR08 | Online platba objednávky | 1 | sekvenční, stavový | Webová aplikace, Platby, Objednávky |
| FR09 | E-mailová potvrzení | 1 | sekvenční, stavový | Notifikace |
| FR10 | Správa nabídky | 2 | – | Autentizace, Katalog, Webová aplikace |
| FR11 | Správa stavů objednávek | 1 | stavový | Objednávky, Autentizace, Webová aplikace |
| FR12 | Našeptávání adresy | 1 | – | Webová aplikace |

# Případy užití

Slovní popis případů užití z [Use Case diagramu](uml/use-case.svg). Aktéři jsou popsáni v [Aktérech](actors.md), požadavky v [Requirements](requirements.md).

Jak číst scénáře:

- Tabulka **Hlavní scénář** zachycuje komunikaci aktéra se systémem: vlevo je akce aktéra, vpravo odezva systému.
- *Systém* je e-shop jako celek, v sekvenčních diagramech ho představuje účastník **Web**.
- Metody v závorkách odpovídají [třídám](classes.md) z class diagramu.
- Chybové stavy (prázdný košík, chybějící údaje) se ošetřují v uživatelském rozhraní. Sekvenční diagramy zachycují jen úspěšný průběh, u objednávky je chyba uvedena v poznámce.

## Přehled

| ID | Případ užití | Aktér | Požadavek | Vztahy |
| --- | --- | --- | --- | --- |
| UC01 | Zobrazit nabídku koblih | Zákazník | FR01 | rozšiřuje ho UC02 |
| UC02 | Zobrazit detail koblihy | Zákazník | FR02 | `«extend»` UC01 |
| UC03 | Personalizovat koblihu | Zákazník | FR03 | je součástí UC04 |
| UC04 | Přidat koblihu do košíku | Zákazník | FR04 | `«include»` UC03 |
| UC05 | Zobrazit košík | Zákazník | FR05 | rozšiřuje ho UC06 |
| UC06 | Odebrat položku z košíku | Zákazník | FR06 | `«extend»` UC05 |
| UC07 | Vytvořit objednávku | Zákazník | FR07 | `«include»` UC08, UC09 |
| UC08 | Zadat doručovací údaje | Zákazník | FR07 | je součástí UC07 |
| UC09 | Zobrazit potvrzení objednávky | Zákazník | FR07 | je součástí UC07 |
| UC10 | Zobrazit souhrn košíku | Zákazník | FR05 | |
| UC11 | Aktualizovat nabídku koblih | Administrátor | FR10 | priorita Could |

---

## UC01 – Zobrazit nabídku koblih

- **Aktér:** Zákazník
- **Požadavek:** FR01
- **Cíl:** Zákazník se seznámí s nabídkou koblih.
- **Předpoklady:** žádné, stačí otevřít e-shop.
- **Následné podmínky:** zákazníkovi je zobrazena nabídka, stav systému se nemění.
- **Vztahy:** UC02 tento případ užití rozšiřuje (zákazník si může zobrazit detail koblihy).

### Hlavní scénář UC01

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Otevře e-shop. | |
| 2 | | Načte koblihy z katalogu (`Catalog.getDonuts()`). |
| 3 | | Zobrazí nabídku – u každé koblihy název, popis a cenu. |

### Alternativní scénáře UC01

- 2a. Katalog neobsahuje žádnou koblihu: systém zobrazí hlášení „Nabídka je prázdná“ a případ užití končí.

Diagramy: [aktivity](uml/activity-catalog.svg), [sekvenční](uml/sequence-catalog.svg).

---

## UC02 – Zobrazit detail koblihy

- **Aktér:** Zákazník
- **Požadavek:** FR02
- **Cíl:** Zákazník si prohlédne podrobnosti vybrané koblihy.
- **Předpoklady:** je zobrazena nabídka koblih (UC01).
- **Následné podmínky:** je zobrazen detail vybrané koblihy, stav systému se nemění.
- **Vztahy:** rozšiřuje UC01 (`«extend»`) – provede se jen tehdy, když zákazník koblihu vybere.

### Hlavní scénář UC02

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Vybere koblihu v nabídce. | |
| 2 | | Vyhledá koblihu v katalogu podle id (`Catalog.getDonut(id)`). |
| 3 | | Zobrazí detail koblihy – název, popis a cenu. |

### Alternativní scénáře UC02

- 2a. Kobliha s daným id v katalogu není (`getDonut` vrátí `null`): systém zobrazí hlášení „Kobliha nebyla nalezena“ a případ užití končí.

Diagramy: [aktivity](uml/activity-catalog.svg), [sekvenční](uml/sequence-catalog.svg).

---

## UC03 – Personalizovat koblihu

- **Aktér:** Zákazník
- **Požadavek:** FR03
- **Cíl:** Zákazník zvolí náplň a polevu koblihy.
- **Předpoklady:** zákazník zahájil přidání koblihy do košíku (UC04) z jejího detailu.
- **Následné podmínky:** existuje personalizovaná položka košíku (zatím není v košíku).
- **Pravidla:** náplň i polevu zákazník vždy zvolí, neutrální volbou je „bez náplně“, resp. „bez polevy“. Personalizace nemění cenu koblihy.
- **Vztahy:** je součástí UC04 (`«include»`).

### Hlavní scénář UC03

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | | Zobrazí nabídku náplní a polev. |
| 2 | Zvolí náplň. | |
| 3 | Zvolí polevu. | |
| 4 | | Vytvoří položku košíku s vybranou personalizací (`CartItem`, `customize(filling, topping)`). |
| 5 | | Zobrazí personalizovanou koblihu a její cenu. |

### Alternativní scénáře UC03

- 5a. Zákazník chce volbu změnit: vrací se ke kroku 2 (lze opakovat).
- 5b. Zákazník personalizaci zruší: položka se do košíku nepřidá, systém znovu zobrazí detail koblihy (UC02) a případ užití končí.

Diagramy: [aktivity](uml/activity-add-to-cart.svg), [sekvenční](uml/sequence-catalog.svg).

---

## UC04 – Přidat koblihu do košíku

- **Aktér:** Zákazník
- **Požadavek:** FR04
- **Cíl:** personalizovaná kobliha se dostane do košíku.
- **Předpoklady:** zákazník si prohlíží detail koblihy (UC02).
- **Následné podmínky:** košík obsahuje o jednu položku víc, celková cena košíku vzrostla o cenu koblihy a souhrn košíku je aktuální.
- **Pravidla:** každá položka košíku představuje jednu koblihu, více kusů se přidává jako více položek.
- **Vztahy:** zahrnuje UC03 (`«include»`). Změna volby před přidáním se řeší v UC03 (5a).

### Hlavní scénář UC04

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Zvolí koblihu k personalizaci. | |
| 2 | | Zahájí UC03 – Personalizovat koblihu a po jeho dokončení zobrazí personalizovanou koblihu s cenou. |
| 3 | Zvolí „Přidat do košíku“. | |
| 4 | | Přidá položku do košíku (`Cart.addItem(item)`). |
| 5 | | Aktualizuje souhrn košíku. |
| 6 | | Zobrazí potvrzení „Položka přidána“ a nabídku koblih (UC01). |

Diagramy: [aktivity](uml/activity-add-to-cart.svg), [sekvenční](uml/sequence-cart.svg).

---

## UC05 – Zobrazit košík

- **Aktér:** Zákazník
- **Požadavek:** FR05
- **Cíl:** Zákazník vidí, co má v košíku a kolik to stojí.
- **Předpoklady:** žádné, košík může být prázdný.
- **Následné podmínky:** je zobrazen aktuální obsah košíku, stav systému se nemění.
- **Vztahy:** UC06 tento případ užití rozšiřuje. Z košíku může zákazník zahájit UC07.

### Hlavní scénář UC05

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Otevře košík. | |
| 2 | | Načte položky košíku (`Cart.getItems()`). |
| 3 | | Vypočítá celkovou cenu (`Cart.getTotal()`). |
| 4 | | Zobrazí položky (kobliha, náplň, poleva, cena) a celkovou cenu. |

### Alternativní scénáře UC05

- 4a. Košík je prázdný: systém místo položek zobrazí hlášení „Košík je prázdný“ a případ užití končí.

Diagramy: [aktivity](uml/activity-cart.svg), [sekvenční](uml/sequence-cart.svg).

---

## UC06 – Odebrat položku z košíku

- **Aktér:** Zákazník
- **Požadavek:** FR06
- **Cíl:** Zákazník odstraní nechtěnou položku z košíku.
- **Předpoklady:** je zobrazen neprázdný košík (UC05).
- **Následné podmínky:** položka už v košíku není, celková cena se snížila o její cenu a souhrn košíku je aktuální.
- **Vztahy:** rozšiřuje UC05 (`«extend»`) – provede se jen tehdy, když zákazník odebrání zvolí.

### Hlavní scénář UC06

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Zvolí odebrání vybrané položky. | |
| 2 | | Odebere položku z košíku (`Cart.removeItem(id)`). |
| 3 | | Aktualizuje souhrn košíku. |
| 4 | | Znovu zobrazí košík (UC05). |

### Alternativní scénáře UC06

- 1a. Zákazník žádnou položku odebírat nechce: UC06 se neprovede a UC05 končí.

Diagramy: [aktivity](uml/activity-cart.svg), [sekvenční](uml/sequence-cart.svg).

---

## UC07 – Vytvořit objednávku

- **Aktér:** Zákazník
- **Požadavek:** FR07
- **Cíl:** Zákazník odešle objednávku koblih na zadanou adresu.
- **Předpoklady:** košík obsahuje alespoň jednu položku.
- **Následné podmínky:** existuje nová objednávka (číslo, jméno, e-mail, doručovací adresa, kopie položek, celková cena), košík je prázdný a souhrn košíku je aktuální.
- **Pravidla:** objednávka vyžaduje neprázdný košík, jméno, e-mail a doručovací adresu a uchovává kopie položek a celkovou cenu. Online platbu (FR08) a e-mailová potvrzení (FR09) popisuje [architektura](architecture.md#22-workflow-procesní-pohled), doručení zajišťuje cukrárna.
- **Vztahy:** zahrnuje UC08 a UC09 (`«include»`).

### Hlavní scénář UC07

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Zvolí „Objednat“ v košíku. | |
| 2 | | Ověří, že košík není prázdný. |
| 3 | | Zahájí UC08 – Zadat doručovací údaje. |
| 4 | | Vytvoří objednávku (`Cart.createOrder(customerName, customerEmail, deliveryAddress)`) a uloží do ní kopie položek a celkovou cenu. |
| 5 | | Vyprázdní košík a aktualizuje souhrn košíku. |
| 6 | | Zobrazí potvrzení objednávky (UC09). |

### Alternativní scénáře UC07

- 2a. Košík je prázdný: systém zobrazí hlášení „Košík je prázdný“, objednávka se nevytvoří a případ užití končí.

Diagramy: [aktivity](uml/activity-order.svg), [sekvenční](uml/sequence-order.svg).

---

## UC08 – Zadat doručovací údaje

- **Aktér:** Zákazník
- **Požadavek:** FR07
- **Cíl:** systém získá jméno a e-mail zákazníka a doručovací adresu.
- **Předpoklady:** zákazník zvolil „Objednat“ a košík není prázdný (UC07).
- **Následné podmínky:** systém má vyplněné jméno, e-mail a doručovací adresu a předá je do `createOrder`.
- **Vztahy:** je součástí UC07 (`«include»`).
- **Poznámka:** doručovací adresu lze našeptávat z externí adresní služby (FR12).

### Hlavní scénář UC08

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | | Zobrazí formulář (jméno, e-mail, doručovací adresa). |
| 2 | Vyplní jméno, e-mail a doručovací adresu. | |
| 3 | Potvrdí objednávku. | |
| 4 | | Ověří, že jsou všechny údaje vyplněné a e-mail je platný. |

### Alternativní scénáře UC08

- 4a. Jméno, e-mail nebo adresa chybí nebo e-mail není platný: systém zobrazí chybové hlášení a vrátí zákazníka k formuláři (krok 2).

Diagramy: [aktivity](uml/activity-order.svg), [sekvenční](uml/sequence-order.svg).

---

## UC09 – Zobrazit potvrzení objednávky

- **Aktér:** Zákazník
- **Požadavek:** FR07
- **Cíl:** Zákazník ví, že objednávka vznikla, a vidí její obsah.
- **Předpoklady:** objednávka byla úspěšně vytvořena (UC07, krok 4).
- **Následné podmínky:** je zobrazeno potvrzení, stav systému se nemění.
- **Vztahy:** je součástí UC07 (`«include»`).

### Hlavní scénář UC09

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | | Zobrazí potvrzení objednávky – číslo, jméno, doručovací adresu, objednané koblihy a celkovou cenu (`Order.getTotal()`). |
| 2 | Zvolí „Pokračovat v nákupu“. | |
| 3 | | Zobrazí nabídku koblih (UC01). |

Diagramy: [aktivity](uml/activity-order.svg), [sekvenční](uml/sequence-order.svg).

---

## UC10 – Zobrazit souhrn košíku

- **Aktér:** Zákazník
- **Požadavek:** FR05
- **Cíl:** Zákazník má na každé stránce přehled o počtu položek v košíku a jejich ceně.
- **Předpoklady:** žádné.
- **Následné podmínky:** je zobrazen aktuální souhrn, stav systému se nemění.
- **Poznámka:** souhrn se znovu zobrazí po každé změně košíku (přidání v UC04, odebrání v UC06, vyprázdnění v UC07).

### Hlavní scénář UC10

| Krok | Zákazník | Systém |
| --- | --- | --- |
| 1 | Otevře libovolnou stránku e-shopu. | |
| 2 | | Načte položky a celkovou cenu košíku (`Cart.getItems()`, `Cart.getTotal()`). |
| 3 | | Zobrazí souhrn – počet položek a celkovou cenu. |

### Alternativní scénáře UC10

- 3a. Košík je prázdný: souhrn ukazuje nulový počet položek a nulovou cenu.

Diagram: [stavový](uml/state-diagram.svg) (region „Obsah košíku“).

---

## UC11 – Aktualizovat nabídku koblih

- **Aktér:** Administrátor
- **Požadavek:** FR10, vychází z BR01 (bez aktuální nabídky nelze koblihy prodávat).
- **Cíl:** Administrátor udržuje nabídku aktuální – přidá, upraví nebo odebere koblihu.
- **Předpoklady:** Administrátor je přihlášen.
- **Následné podmínky:** katalog obsahuje aktualizovanou nabídku, zákazníci ji vidí v UC01 a UC02.
- **Rozsah:** priorita Could. Do realizace FR10 se nabídka upravuje přímo v databázi. Průběh je zakreslen ve [workflow správy nabídky](architecture.md#222-správa-nabídky-koblih).

### Hlavní scénář UC11

| Krok | Administrátor | Systém |
| --- | --- | --- |
| 1 | Zvolí koblihu k úpravě nebo přidání nové. | |
| 2 | | Zobrazí údaje koblihy (název, popis, cena). |
| 3 | Upraví údaje a uloží je. | |
| 4 | | Ověří údaje a aktualizuje katalog. |

### Alternativní scénáře UC11

- 4a. Údaje nejsou platné (např. chybí název nebo cena): systém změnu odmítne a vrátí administrátora k úpravě (krok 3).

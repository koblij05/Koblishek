# Aktéři

Aktér je role mimo systém, která s e-shopem komunikuje. Aktéři jsou zakresleni v [Use Case diagramu](uml/use-case.svg), jejich případy užití jsou popsány v [Případech užití](use-cases.md).

## Zákazník

- **Typ:** primární aktér – iniciuje většinu případů užití a pro něj je systém určen.
- **Kdo to je:** návštěvník e-shopu, který si chce vybrat a objednat koblihy. Nemusí se registrovat ani přihlašovat, systém ho zná jen podle jména a e-mailu zadaného při objednávce.
- **Cíl:** vybrat si koblihy, upravit je podle chuti (náplň a poleva), vložit je do košíku a odeslat objednávku s doručovací adresou a zaplatit ji online.
- **Očekávání:** jednoduché ovládání, použitelnost na mobilu i na počítači, srozumitelný a čitelný design (NFR01, NFR02, NFR04).
- **Případy užití:** UC01–UC10.

## Administrátor

- **Typ:** sekundární (podpůrný) aktér – sám neobjednává, ale stará se o obsah, bez kterého by e-shop neměl co prodávat.
- **Kdo to je:** majitel nebo správce fiktivní cukrárny Koblishek.
- **Cíl:** udržovat nabídku koblih aktuální (název, popis, cena) a vyřizovat objednávky změnou jejich stavu (FR10, FR11).
- **Případy užití:** UC11.
- **Rozsah:** správa nabídky (FR10) a správa stavů objednávek (FR11) mají prioritu Could. Do jejich realizace se nabídka i stavy upravují přímo v databázi, proto je UC11 v diagramu zakreslen čárkovaně.

## Externí systémy

E-shop komunikuje se třemi externími systémy (podrobně v [architektuře](architecture.md#25-integrační-architektura)). Z pohledu e-shopu jsou to podpůrní (sekundární) aktéři, kteří sami nic neiniciují kromě oznámení výsledku platby. Use Case diagram zachycuje jen osoby, proto v něm externí systémy nejsou:

| Externí systém | Role | Požadavek |
| --- | --- | --- |
| Platební brána | přijímá platby kartou a oznamuje výsledek platby | FR08 |
| E-mailová služba | doručuje e-maily zákazníkům a cukrárně | FR09 |
| Adresní služba (volitelná) | našeptává doručovací adresy | FR12 |

Doručování koblih zajišťuje cukrárna sama mimo e-shop. E-shop eviduje jen stav objednávky (FR11) a s žádnou doručovací službou nekomunikuje.

## Přehled: kdo používá který případ užití

| Případ užití | Zákazník | Administrátor |
| --- | :---: | :---: |
| UC01 – Zobrazit nabídku koblih | ✔ | |
| UC02 – Zobrazit detail koblihy | ✔ | |
| UC03 – Personalizovat koblihu | ✔ | |
| UC04 – Přidat koblihu do košíku | ✔ | |
| UC05 – Zobrazit košík | ✔ | |
| UC06 – Odebrat položku z košíku | ✔ | |
| UC07 – Vytvořit objednávku | ✔ | |
| UC08 – Zadat doručovací údaje | ✔ | |
| UC09 – Zobrazit potvrzení objednávky | ✔ | |
| UC10 – Zobrazit souhrn košíku | ✔ | |
| UC11 – Aktualizovat nabídku koblih | | ✔ |

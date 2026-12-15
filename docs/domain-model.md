# Doménový model

Doménový model popisuje pojmy z oblasti prodeje koblih a vztahy mezi nimi tak, jak je vidí zákazník. Neobsahuje metody ani technické detaily, ty jsou v [class diagramu](classes.md).

![Doménový model](uml/domain-model.svg)

[Draw.io source](uml/domain-model.drawio)

## Pojmy

| Pojem | Význam | Atributy | Odpovídá v class diagramu |
| --- | --- | --- | --- |
| Katalog | všechny koblihy, které cukrárna nabízí | – | `Catalog` |
| Kobliha | produkt v nabídce | název, popis, cena | `Donut` (`name`, `description`, `price`) |
| Náplň | náplň koblihy včetně neutrální volby „bez náplně“ | název | atribut `CartItem.filling` (řetězec) |
| Poleva | poleva koblihy včetně neutrální volby „bez polevy“ | název | atribut `CartItem.topping` (řetězec) |
| Položka košíku | jedna personalizovaná kobliha | – | `CartItem` |
| Košík | položky, které si zákazník zatím vybral | – | `Cart` |
| Zákazník | ten, kdo koblihy vybírá a objednává | jméno, e-mail | atributy `Order.customerName`, `Order.customerEmail` |
| Objednávka | odeslaný nákup s doručovací adresou | číslo, doručovací adresa, celková cena | `Order` (`id`, `deliveryAddress`, `total`) |

## Vztahy

| Vztah | Násobnost | Poznámka |
| --- | --- | --- |
| Katalog nabízí Koblihy | 1 : 0..* | |
| Kobliha je vybrána v Položkách košíku | 1 : 0..* | stejnou koblihu lze vybrat opakovaně |
| Položka košíku má Náplň | 0..* : 1 | |
| Položka košíku má Polevu | 0..* : 1 | |
| Košík obsahuje Položky košíku | 1 : 0..* | |
| Zákazník používá Košík | 1 : 1 | |
| Objednávka obsahuje kopie Položek košíku | 1 : 1..* | objednávka obsahuje alespoň jednu položku |
| Zákazník podává Objednávky | 1 : 0..* | |

## Vztah k návrhu

Doménový model je záměrně obecnější než [class diagram](classes.md):

- Náplň a poleva jsou v návrhu jen textové atributy položky košíku (`filling`, `topping`), nikoli samostatné třídy.
- Zákazník není třída. E-shop nemá registraci ani přihlášení, třída `Cart` na zákazníka neodkazuje a jeho jméno a e-mail se uchovávají jen v objednávce (`Order.customerName`, `Order.customerEmail`).
- Objednávka uchovává kopie položek a celkovou cenu (viz pravidla v [classes.md](classes.md)).

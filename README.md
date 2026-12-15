# Koblishek

Jednoduchý fiktivní e-shop na personalizované koblihy.

## Popis problému

Fiktivní cukrárna Koblishek chce prodávat koblihy online (BR01) a odlišit se od konkurence tím, že si zákazník může každou koblihu přizpůsobit podle chuti – zvolit náplň a polevu (BR02).

Řešením je webový e-shop, který běží v běžném prohlížeči na počítači i na mobilu: zákazník si prohlédne nabídku, personalizuje koblihu, vloží ji do košíku a odešle objednávku se jménem, e-mailem a doručovací adresou, kterou mu na přání napoví externí adresní služba. Zaplatit může online kartou na stránce externí platební brány, o zaplacené objednávce dostane e-mail a cukrárna ji vyřídí a doručí. Majitel cukrárny (administrátor) spravuje nabídku a stavy objednávek.

Přínosem je, že cukrárna může přijímat a vyřizovat objednávky bez osobního kontaktu se zákazníkem a bez ruční evidence a přitom sama nezpracovává údaje o platebních kartách.

## Cíl projektu

Návrh a implementace jednoduchého e-shopu, na kterém budu demonstrovat základní principy softwarového inženýrství. Dokumentace vzniká postupně v rámci cvičení LAB1–LAB3: zadání a tech stack, požadavky a návrh tříd v UML, architektura systému a katalog požadavků.

## Tech stack

- Frontend: HTML, CSS, JavaScript (běží v prohlížeči, bez pluginů)
- Backend: Node.js, REST API (JSON, specifikace OpenAPI 3)
- Databáze: PostgreSQL
- Externí služby: platební brána (REST, webhook), e-mail (SMTP), adresní služba (REST)
- Verzování a správa projektu: Git, GitHub (Issues pro požadavky, Projects pro Kanban)
- Dokumentace: Markdown, UML a C4 diagramy (draw.io)

## Metodika vývoje

- Model: iterativní vývoj (Cycle)
- Přístup: zjednodušený Scrum
- Evidence úkolů: Kanban (To Do, In Progress, Done) – [GitHub Project](https://github.com/users/koblij05/projects/2)
- Průběh iterace: plánování, návrh, implementace, testování, vyhodnocení

## Dokumentace

- [Požadavky](docs/requirements.md) – správa požadavků a katalog ([issues v GitHubu](https://github.com/koblij05/Koblishek/issues?q=label%3Apo%C5%BEadavek))
- [Aktéři](docs/actors.md)
- [Případy užití](docs/use-cases.md)
- [Doménový model](docs/domain-model.md)
- [Třídy](docs/classes.md)
- [Architektura](docs/architecture.md) – workflow, chování, komponenty a integrace

## UML

### Use Case diagram

Zákazník (UC01–UC10) a administrátor (UC11, priorita Could). Slovní popis je v [Případech užití](docs/use-cases.md).

![Use Case diagram](docs/uml/use-case.svg)

[Draw.io source](docs/uml/use-case.drawio)

### Activity diagrams

[Draw.io source](docs/uml/activity-diagrams.drawio) (čtyři stránky)

#### Nabídka a detail koblihy (UC01, UC02)

![Activity - nabídka a detail](docs/uml/activity-catalog.svg)

#### Personalizace a přidání do košíku (UC03, UC04)

![Activity - personalizace a přidání do košíku](docs/uml/activity-add-to-cart.svg)

#### Zobrazení košíku a odebrání položky (UC05, UC06)

![Activity - košík](docs/uml/activity-cart.svg)

#### Vytvoření objednávky (UC07–UC09)

![Activity - objednávka](docs/uml/activity-order.svg)

### Domain model

![Domain model](docs/uml/domain-model.svg)

[Draw.io source](docs/uml/domain-model.drawio)

### Class diagram

![Class diagram](docs/uml/class-diagram.svg)

[Draw.io source](docs/uml/class-diagram.drawio)

### Sequence diagrams

[Draw.io source](docs/uml/sequence-diagrams.drawio)

#### Katalog a personalizace (FR01–FR03)

![Sequence - katalog](docs/uml/sequence-catalog.svg)

#### Práce s košíkem (FR04–FR06)

![Sequence - košík](docs/uml/sequence-cart.svg)

#### Vytvoření objednávky (FR07)

![Sequence - objednávka](docs/uml/sequence-order.svg)

### State diagram

Stavy celého systému: navigace (nabídka, detail, personalizace, košík, doručovací údaje, potvrzení) a souběžně obsah košíku (prázdný / neprázdný).

![State diagram](docs/uml/state-diagram.svg)

[Draw.io source](docs/uml/state-diagram.drawio)

### Architektura

Diagramy architektury s komentářem jsou v dokumentu [Architektura](docs/architecture.md):

- Workflow: [objednávka koblih](docs/uml/workflow-order.svg), [správa nabídky](docs/uml/workflow-offer.svg) ([Draw.io source](docs/uml/workflow-diagrams.drawio))
- Sekvenční diagram: [objednávka s online platbou](docs/uml/sequence-checkout.svg) ([Draw.io source](docs/uml/sequence-checkout.drawio))
- Stavový diagram: [stav objednávky](docs/uml/state-order.svg) ([Draw.io source](docs/uml/state-order.drawio))
- Komponentový diagram: [komponenty a rozhraní](docs/uml/component-diagram.svg) ([Draw.io source](docs/uml/component-diagram.drawio))
- C4 diagramy: [kontext](docs/uml/c4-context.svg), [kontejnery](docs/uml/c4-container.svg) ([Draw.io source](docs/uml/c4-diagrams.drawio))

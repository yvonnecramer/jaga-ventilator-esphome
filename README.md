# Jaga Strada Hybrid ventilatoren sturen met Home Assistant

Een kleine tussenprint (M5Stack Atom S3 Lite + LM358) die tussen de Jaga-print en de ventilatorstekker komt. Het bedieningspaneeltje op de radiator blijft werken zoals altijd, en Home Assistant kan meekijken en de ventilatorsnelheid overnemen: traploos van veel zachter dan stand 1 tot het volle vermogen van stand 3.

*English summary: an ESPHome add-on board for Jaga Strada Hybrid fan convectors. It sits between the Jaga controller and the fan plug, reads the fan speed the controller asks for, and lets Home Assistant override it from very quiet up to full speed, while the original control panel keeps working. The documentation is in Dutch.*

## Wat het doet

- Standaard volgt de ventilator het paneeltje, precies zoals voorheen. De bewaking op watertemperatuur en de automatische omschakeling tussen verwarmen en koelen van de Jaga blijven dus werken.
- In Home Assistant zie je welke stand op het paneel gekozen is en hoe hard de ventilator draait.
- Met een schuif van 0 tot 100% neem je de snelheid over. 1% is veel zachter dan stand 1.
- De ventilator kan ook draaien als de Jaga er zelf niet om vraagt.
- Kiest iemand op het paneel een andere stand, of druk je in Home Assistant op Auto, dan volgt de ventilator weer het paneel.
- De regeling draait op de Atom zelf en werkt dus ook als Home Assistant of de wifi wegvalt.
- Aan de Jaga-print verandert niets. Met de ventilatorstekker terug op de Jaga-print is alles weer origineel.

## Hoe het werkt

De Jaga-print stuurt de ventilatoren met een gelijkspanning op de witte draad van de ventilatorstekker (geen PWM): 0 V in standby, ongeveer 10,5 V op stand 1, 12,5 V op stand 2 en 21,5 V op stand 3. De tussenprint meet die spanning en geeft de ventilatoren een eigen stuurspanning van 0 tot 21,5 V.

```mermaid
flowchart LR
    G["Groene stekker Jaga-print<br/>24 V en GND, altijd aan"] --> T["Tussenprint<br/>LM358"]
    J["Ventilatoraansluiting Jaga-print<br/>stuursignaal en GND"] --> T
    T -- "meting (G5)" --> A["Atom S3 Lite<br/>ESPHome"]
    A -- "PWM (G6)" --> T
    T -- "24 V, GND, stuurspanning" --> V["Ventilatoren"]
    A <-. wifi .-> H["Home Assistant"]
    G --> M["Step-down 24 V naar 5 V"] -- USB --> A
```

## Waarop getest

- Jaga Strada Hybrid ACO, hoogte 65, type 16, lengte 120 cm (7 ventilatoren). Het ontwerp draait sinds december 2026 op drie van deze radiatoren.
- Controller JDPC, print 2206101 rev 1, model DPC.HCB623/160/15/ACO, firmware 3.82, draaischakelaar op stand B.
- De radiator van 160 cm en koelen zijn nog niet getest, zie [docs/metingen.md](docs/metingen.md).

Heb je een andere Jaga of een andere print, meet dan eerst of het principe bij jou klopt. In [docs/aansluiten-en-ijken.md](docs/aansluiten-en-ijken.md) staat welke metingen dat zijn.

## Inhoud

| Bestand | Wat |
| --- | --- |
| [docs/onderdelen.md](docs/onderdelen.md) | Onderdelenlijst en gereedschap |
| [docs/schema.md](docs/schema.md) | Schema van de tussenprint en uitleg |
| [docs/schema.pdf](docs/schema.pdf) | Hetzelfde schema als getekend circuitdiagram (pdf) |
| [docs/bouwen.md](docs/bouwen.md) | Indeling van de gaatjesprint, soldeervolgorde en controlemetingen |
| [docs/aansluiten-en-ijken.md](docs/aansluiten-en-ijken.md) | Aansluiten op de Jaga, vooraf meten en ijken |
| [docs/metingen.md](docs/metingen.md) | Mijn meetwaarden, bekende beperkingen en open punten |
| [esphome/jaga-ventilator.yaml](esphome/jaga-ventilator.yaml) | ESPHome-configuratie voor de Atom |
| [esphome/secrets.yaml.example](esphome/secrets.yaml.example) | Voorbeeld van de benodigde secrets |
| [home-assistant/dashboard-kaart.yaml](home-assistant/dashboard-kaart.yaml) | Dashboardkaart met schuif en knop Auto |

## In het kort nabouwen

1. Meet aan je eigen Jaga of het stuursignaal en de stekkers overeenkomen ([aansluiten en ijken](docs/aansluiten-en-ijken.md)).
2. Bestel de [onderdelen](docs/onderdelen.md).
3. Zet de [ESPHome-configuratie](esphome/jaga-ventilator.yaml) op de Atom.
4. Soldeer de print volgens [bouwen](docs/bouwen.md) en test hem op 15 V aan je bureau.
5. Sluit hem aan op de Jaga en ijk de instelwaarden.
6. Zet de [kaart](home-assistant/dashboard-kaart.yaml) op je dashboard.

## Bediening in Home Assistant

| Entiteit | Soort | Betekenis |
| --- | --- | --- |
| Jaga vraag | Sensor (V) | Het stuursignaal dat de Jaga afgeeft |
| Paneelstand | Sensor, 0 tot 3 | De op het paneel gekozen stand; 0 als de Jaga niet om de ventilator vraagt |
| Jaga vraagt ventilator | Binary sensor | Aan als de paneelstand 1, 2 of 3 is |
| Ventilator snelheid | Schuif, 0 tot 100% | Toont hoe hard de ventilator nu draait. Verschuiven neemt de snelheid over |
| Auto | Knop | Geeft de regie terug aan de Jaga: zet beide schakelaars uit |
| Home Assistant bepaalt snelheid | Schakelaar | Aan: de met de schuif gekozen snelheid geldt in plaats van de paneelstand |
| Ook draaien zonder Jaga | Schakelaar | Aan: de ventilator draait ook als de Jaga niet vraagt |

Wat de ventilator doet:

| Home Assistant bepaalt snelheid | Ook draaien zonder Jaga | Jaga vraagt | Jaga vraagt niet |
| --- | --- | --- | --- |
| Uit | Uit | Stand van het paneel | Stil |
| Aan | Uit | Gekozen snelheid (0 = stil) | Stil |
| Aan | Aan | Gekozen snelheid (0 = stil) | Gekozen snelheid (0 = stil) |
| Uit | Aan | Stand van het paneel | Gekozen snelheid |

De regels:

- De Atom herkent de paneelstand uit de gemeten spanning. Een nieuwe stand geldt pas als hij 2 seconden stabiel is; de ventilator reageert na ongeveer 5 seconden.
- Zonder overname stuurt de Atom de spanning uit die de Jaga zelf bij die stand geeft.
- De schuif verzetten zet "Home Assistant bepaalt snelheid" aan. Vraagt de Jaga op dat moment niet en is de waarde boven 0, dan gaat ook "Ook draaien zonder Jaga" aan. Op 0 gaat die laatste weer uit.
- Kiest iemand op het paneel een andere stand, dan gaan beide schakelaars uit. Aan en uit gaan van de Jaga zelf telt niet als een andere stand.
- 1% is ongeveer 5 V op de ventilator en 100% is 21,5 V, lineair daartussen. 0% is uit.
- De ventilatoren starten niet op een lage spanning. Vanuit stilstand krijgen ze daarom eerst 8 seconden minimaal 12 V, daarna de gevraagde waarde.

Voor automatiseringen: een automatisering die "Ventilator snelheid" zet, doet hetzelfde als iemand die de schuif verschuift. Gebeurt dat terwijl de Jaga niet vraagt, dan gaat de ventilator dus draaien zonder Jaga. Wil je alleen de snelheid begrenzen, zet dan daarna "Ook draaien zonder Jaga" uit. Terug naar het paneel gaat met een druk op Auto.

## Op eigen risico

Dit is een hobbyproject en geen product van of namens Jaga. Je sluit eigen elektronica aan op de print van je radiator; dat kan gevolgen hebben voor je garantie en bij een fout kan er iets stukgaan. Het gaat om 24 V gelijkspanning, maar haal toch de spanning van de Jaga voordat je stekkers verwisselt, en isoleer de print en losse draden van de metalen omkasting. Nabouwen doe je op eigen risico.

## Licentie

MIT, zie [LICENSE](LICENSE).

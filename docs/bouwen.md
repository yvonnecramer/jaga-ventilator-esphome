# De print bouwen

Alles past op een gaatjesprint van 5 bij 7 cm met losse eilandjes. De aanduidingen hieronder zijn die van het bordje zelf: rijen A (onder) tot X (boven, bij de tekst PY-5CM*7CM) en kolommen 1 tot 18. Op de bedrukte kant staat kolom 18 links; op de koperkant staat kolom 1 links. Heeft jouw bordje een andere indeling, bouw dan vanuit het [schema](schema.md).

![Indeling van de tussenprint: links de bedrukte kant met de onderdelen, rechts de koperkant met de verbindingen](afbeeldingen/indeling-gaatjesprint.png)

Links de bedrukte kant met de onderdelen, rechts de koperkant met de verbindingen. Gekleurde lijnen zijn blanke draad of soldeerbruggen; de witte rondjes zijn gaatjes waar een pootje doorheen komt.

## Onderdelen, vanaf de bedrukte kant

| Onderdeel | Waarde | Gaatjes |
| --- | --- | --- |
| IC-voetje met LM358 | | Kolom 11 (pen 1 tot 4: Q11, P11, O11, N11) en kolom 8 (pen 5 tot 8: N8, O8, P8, Q8), inkeping naar rij Q |
| R1 | 10 kΩ | Q12 en U12 |
| R2 | 2,2 kΩ | P13 en U13 |
| R3 | 2,2 kΩ | P12 en I12 |
| R4 | 100 Ω | Q15 en U15 |
| R5 | 10 kΩ | O17 en G17 |
| R6 | 1 MΩ | O13 en I13 |
| R7 | 100 kΩ | E9 en E5 |
| R8 | 10 kΩ | E11 en I11 |
| C1 | Elco 10 µF | Plus in O15, min in N15 |
| C2 | 100 nF | E10 en I10 |
| C3 | 100 nF | Q7 en N7 |
| C4 | Elco 10 µF | Plus in N5, min in N3 |
| K2, JST-XH-printconnector | | S5 (24 V), S4 (stuursignaal), S3 (GND) |
| K4, schroefklem 2-polig | | X5 (24 V) en X4 (GND), opening naar de bovenrand |
| K3, schroefklem 3-polig | | A17 (G6), A16 (G), A15 (G5), opening naar de onderrand |
| K1, JST-XH-kabeltje | | Signaaldraad (middelste contact) in D5, GND-draad in I2, 24 V-draad blijft los met krimpkous |
| Voedingsmodule | | Plus in K5, min in K3 |
| Geïsoleerde draad over de bovenkant | | Van V15 naar Q4 |

Let bij het JST-kabeltje op de positie van de draden en niet op de kleur: de kleuren van een los gekocht kabeltje zeggen niets over de functie. Op de Jaga-print is het van links naar rechts GND, stuursignaal, 24 V.

## Verbindingen aan de koperkant

| Net | Loopt over |
| --- | --- |
| GND | Rij I van I2 tot I16; kolom 16 van A tot I; kolom 15 van I tot N; kolom 11 van I tot N; kolom 8 van I tot N met N7 erbij; kolom 3 van I tot X met X4 erbij |
| 24 V | Kolom 5 van K tot X; rij Q van Q5 tot Q8 |
| Pen 1 van de LM358 | Rij Q van Q11 tot Q15 |
| Pen 2 | Rij P van P11 tot P13 |
| Pen 3, het filterpunt | Rij O van O11 tot O17 |
| Pen 6 en 7 | O8 met P8 |
| Terugkoppeling | U12 met U13 |
| Stuursignaal naar de ventilator | U15 met V15, de geïsoleerde draad, en kolom 4 van Q tot S |
| PWM van de Atom | Kolom 17 van A tot G |
| Meting naar de Atom | Kolom 15 van A tot E; rij E van E9 tot E15 |
| Jaga-signaal | D5 met E5 |

Kolom 15 draagt twee netten: de meting van A tot E en GND van I tot N. F15, G15 en H15 blijven leeg. Kolom 4 loopt bij rij Q tot S tussen GND en 24 V door; dat is de krapste plek.

## Soldeervolgorde

Meet na elke groep op doorgang en weerstand (zie de tabel hieronder).

1. Het voetje, met de brug O8-P8.
2. De terugkoppeling: R1 tot en met R4, rij Q en rij P.
3. Het filter: R5, R6 en C1, rij O en kolom 17.
4. De meting: K3, R7, R8 en C2, rij E en kolom 15.
5. De GND-lijn: rij I en de kolommen 16, 11 en 8.
6. De voeding: K4, K2, C3, C4 en de draden van de module, kolom 5 en kolom 3.
7. De geïsoleerde draad en het kabeltje.
8. Op 15 V testen zonder chip en Atom, daarna met.

## Controlemetingen per groep

Meet aan de koperkant met de multimeter op doorgang of weerstand, zonder spanning op de print en zonder chip in het voetje. Staat er 0 Ω waar een waarde hoort, dan zit er tin tussen twee banen.

| Groep | Meten tussen | Hoort |
| --- | --- | --- |
| 1 | O8 en P8 | Verbonden |
| 1 | P8 en Q8; O8 en N8 | Niet verbonden |
| 1 | Q11 en P11; P11 en O11; O11 en N11 | Niet verbonden |
| 2 | Q11 en Q15; P11 en P13; U12 en U13 | Verbonden |
| 2 | Q11 en U12 | 10 kΩ |
| 2 | P11 en U12; P11 en I12 | 2,2 kΩ |
| 2 | Q11 en U15 | 100 Ω |
| 2 | Q11 en P11 | Ongeveer 12,2 kΩ |
| 2 | P11 en O11 | Niet verbonden |
| 3 | O11 en O17; G17 en B17 | Verbonden |
| 3 | O11 en G17 | 10 kΩ |
| 3 | O11 en I13 | 1 MΩ |
| 3 | O11 en P11; O11 en N11; N15 en N11 | Niet verbonden |
| 4 | A15 en E9; A17 en G17 | Verbonden |
| 4 | E9 en E5 | 100 kΩ |
| 4 | A15 en I11 | 10 kΩ |
| 4 | A15 en A16; A16 en A17; E15 en I15 | Niet verbonden |
| 5 | A16 en N11; A16 en N8; A16 en N15; A16 en I3 | Verbonden |
| 5 | A16 en A15 | 10 kΩ |
| 5 | A16 en A17 | Ongeveer 1 MΩ |
| 5 | N11 en P11 | 2,2 kΩ |
| 5 | N11 en O11 | 1 MΩ |
| 5 | N8 en Q8; N8 en O8 | Niet verbonden |
| 6 | X5 en Q8; X5 en S5; X5 en K5 | Verbonden |
| 6 | X4 en A16; X4 en S3; X4 en N8 | Verbonden |
| 6 | X5 en X4 | Niet verbonden; de waarde loopt een paar seconden op doordat de elco's opladen |
| 6 | S4 en S5; S4 en S3; Q8 en P8 | Niet verbonden |
| 7 | S4 en Q11 | 100 Ω |
| 7 | S4 en S5 | Niet verbonden |
| 7 | S4 en S3 | Ongeveer 14,5 kΩ |
| 7 | Middelste contact van de JST-stekker en E5 | Verbonden |
| 7 | Middelste contact van de JST-stekker en A15 | 100 kΩ |
| 7 | GND-contact van de JST-stekker en A16 | Verbonden |
| 7 | 24 V-contact van de JST-stekker en X5 | Niet verbonden |

## Test op 15 V (groep 8)

Labvoeding op K4 met de stroombegrenzing op 0,30 A: plus op X5, min op X4. Zwarte meetpen op N11.

| Toestand | Meten | Hoort |
| --- | --- | --- |
| Zonder chip en zonder Atom | Stroom op de labvoeding | 0,00 of 0,01 A |
| Zonder chip en zonder Atom | Q8 en S5 | 15 V |
| Zonder chip en zonder Atom | S4, Q11, P11, O11, A15 en A17 | 0 V |
| Zonder chip en zonder Atom | USB-uitgang van de voedingsmodule | Ongeveer 5 V |
| Met chip en Atom, schuif op 40 | S4 | 8 seconden ongeveer 12 V, daarna 11,65 tot 11,75 V |
| Met chip en Atom, schuif op 100 | S4 | Het maximum op 15 V, ongeveer 13,4 V |
| Knop Auto ingedrukt | S4 | 0 V |
| Middelste contact van de JST-stekker aan de plus | Jaga vraag in Home Assistant | Ongeveer 14,8 V; "Jaga vraagt ventilator" gaat na een paar seconden aan |

# Meetwaarden, beperkingen en open punten

## Gemeten aan de Jaga

Jaga Strada Hybrid ACO, controller JDPC (print 2206101 rev 1, model DPC.HCB623/160/15/ACO, firmware 3.82), draaischakelaar op B.

| Onderwerp | Bevinding |
| --- | --- |
| Ventilatoraansluiting op de print | Twee gelijke witte 3-polige aansluitingen, waarvan 1 in gebruik. Van links naar rechts: GND (zwart), stuursignaal (wit), 24 V (rood). Het signaal staat ook op de lege aansluiting |
| Stuursignaal van de Jaga | Gelijkspanning, geen PWM: 0 V in standby, 10 tot 10,75 V op stand 1, 12 tot 12,6 V op stand 2, 21,5 V op stand 3 |
| Stroom in de stuurdraad | Minder dan 0,01 A |
| 24 V op de ventilatoraansluiting | 23,75 V als de Jaga aan staat, 0,1 V in standby |
| 24 V op de groene stekker | 23,85 V, ook in standby. Met 7 ventilatoren op 100% nog 23,8 V |
| Starten van de ventilatoren | Ze hebben 4 tot 5 seconden nodig. Met 12 V gedurende 8 seconden starten alle 7 |
| Laagste stand | Eenmaal draaiend blijven alle 7 lopen op 1% (ongeveer 5 V) |
| 0-10V-ingang van de Jaga (draaischakelaar op 5 of 6) | Werkt, maar 10 V blijft duidelijk onder stand 3 en het paneel doet dan niets meer. Daarom deze tussenprint |

Bezetting van de groene stekker op de Jaga-print, gezien met de print boven en de stekker naar je toe:

| Klem | Functie |
| --- | --- |
| Boven-links | 24 V |
| Boven-midden | 0-10V-ingang |
| Boven-rechts | Raamcontact (naar boven-links) |
| Onder-links | GND |
| Onder-midden | GND voor het stuursignaal |
| Onder-rechts | Onbekend, niet gebruiken |

## Gemeten aan de tussenprint

| Onderwerp | Bevinding |
| --- | --- |
| Meting van het Jaga-signaal | Binnen 2% bij 10, 12 en 15 V met omrekenfactor 11 |
| Versterker op 15 V | 5,23 V bij 1%, 6,69 V bij 10%, 9,18 V bij 25% en 11,65 V bij 40%: binnen 0,06 V van het doel |
| Maximum van de LM358 | Ongeveer 1,4 V onder de voeding |
| Stuursignaal op 100% met 7 ventilatoren | 21,4 V; de Jaga zelf geeft op stand 3 21,55 V |
| Uitgang in rust | 0,00 tot 0,02 V |
| Atom losgekoppeld | De uitgang zakt in ongeveer een halve minuut naar bijna 0 V |
| Draadloos installeren | Valt de voeding binnen een minuut na een installatie weg, dan zet de Atom de vorige versie terug. Laat de voeding na een installatie minstens 2 minuten staan |

## Beperkingen en open punten

- **Uitval.** Valt de Atom of de tussenprint uit, dan staat de ventilator stil. Noodoplossing: de ventilatorstekker terug op de Jaga-print.
- **Radiator van 160 cm.** Volgens de afgiftetabel van Jaga (hoogte 65, type 16) neemt die op stand 3 maximaal 19,6 W op, ongeveer 0,8 A, tegen 14,3 W en 0,6 A voor die van 120 cm. Of de groene stekker dat ook levert zonder in te zakken of warm te worden, heb ik nog niet gemeten.
- **Koelen** is niet getest. Het principe is gelijk, omdat de Jaga ook bij koelen zelf zijn ventilatorsignaal geeft.
- **Verbruik in standby.** De ventilatoren staan altijd onder spanning. Hoeveel ze stilstaand verbruiken is niet gemeten.
- **Startstoot.** Een andere radiator kan een langere of hogere startstoot nodig hebben; die is instelbaar.

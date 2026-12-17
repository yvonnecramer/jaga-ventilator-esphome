# Aansluiten op de Jaga en ijken

## Eerst meten: past dit op mijn Jaga?

Doe deze metingen voordat je onderdelen bestelt. Je hebt alleen een multimeter nodig.

1. **Stuursignaal.** Meet op de ventilatorstekker tussen de zwarte draad (GND) en de witte draad, terwijl de Jaga de ventilatoren laat draaien. Hoort: een gelijkspanning die per stand verschilt (bij mij ongeveer 10,5 V, 12,5 V en 21,5 V) en 0 V in standby. Meet je iets heel anders, bijvoorbeeld een vaste spanning of een PWM-signaal, dan werkt deze print niet zomaar.
2. **Voeding ventilatoren.** Tussen zwart en rood hoort ongeveer 24 V te staan als de Jaga aan staat.
3. **Vaste 24 V.** Zoek op de groene stekker van de Jaga-print de klemmen met 24 V en GND die ook in standby spanning houden (bij mij boven-links en onder-links, zie [metingen](metingen.md)).
4. **Stekker.** Kijk of de ventilatorstekker een 3-polige JST-XH is (steek 2,5 mm). Bij mij past het JST-XH-kabeltje op de ventilatoraansluiting van de Jaga-print en de ventilatorstekker op de JST-XH-printconnector.

## Software op de Atom

1. Voeg in ESPHome een nieuw apparaat toe en zet de inhoud van [jaga-ventilator.yaml](../esphome/jaga-ventilator.yaml) erin. Pas bovenaan `apparaat` en `naam` aan.
2. Zet de waarden uit [secrets.yaml.example](../esphome/secrets.yaml.example) in je eigen secrets.
3. Installeer de eerste keer via USB. Daarna kan het draadloos; laat na een draadloze installatie de voeding minstens 2 minuten staan, anders zet de Atom de vorige versie terug.
4. Voeg het apparaat toe in Home Assistant.

## Aansluiten

Haal eerst de spanning van de Jaga.

1. Twee draden van minimaal 0,5 mm² van de groene stekker naar K4: 24 V (boven-links) en GND (onder-links).
2. Het JST-kabeltje van K1 op een van de twee ventilatoraansluitingen van de Jaga-print. De 24 V-draad van dit kabeltje blijft los en geïsoleerd.
3. De ventilatorstekker van de Jaga-print af en op K2.
4. De Atom op K3: meting naar G5, PWM naar G6, GND naar G. Het USB-kabeltje van de voedingsmodule in de Atom.
5. De draaischakelaar op de Jaga-print blijft op B.
6. Geef de print en de Atom een vaste plek, geïsoleerd van de metalen omkasting.

Controleer na het aanzetten: de Atom komt online, in standby staat de ventilator stil, en bij stand 1, 2 en 3 op het paneel draait de ventilator zoals je gewend bent.

## IJken

Alle instelwaarden staan bovenaan de configuratie onder `substitutions`. Voor een andere Jaga hoeft alleen dat blok te veranderen.

| Instelwaarde | Mijn waarde | Hoe bepaal je hem |
| --- | --- | --- |
| `meetfactor` | 11 | Vergelijk "Jaga vraag" in Home Assistant met de multimeter op het Jaga-signaal. Nieuwe waarde = 11 x gemeten spanning / weergegeven spanning |
| `stand1_v`, `stand2_v`, `stand3_v` | 10,75 / 12,6 / 21,5 V | Meet met de multimeter wat de Jaga zelf geeft op stand 1, 2 en 3 |
| `grens_aan`, `grens_1_2`, `grens_2_3` | 5,0 / 11,7 / 17,0 V | Grenzen tussen de standen: ongeveer midden tussen de gemeten spanningen |
| `min_v` en `max_v` | 5,0 en 21,5 V | Het bereik van de schuif: de spanning bij 1% en bij 100% |
| `vol_v` | 21,6 V | Zet de schuif op 100% en meet het stuursignaal op K2 zonder ventilator. Nieuwe waarde = oude waarde x gemeten spanning / 21,5 |
| `stoot_v` en `stoot_ms` | 12 V en 8000 ms | Startstoot. Starten niet alle ventilatoren vanuit stilstand op een lage stand, maak hem dan langer of hoger |

Stand 1 en stand 2 liggen maar ongeveer 2 V uit elkaar. Zet `grens_1_2` dus echt tussen jouw twee gemeten waarden in.

## Dashboard

Zet de kaart uit [dashboard-kaart.yaml](../home-assistant/dashboard-kaart.yaml) op je dashboard (kaart toevoegen, Manual) en vervang `jaga_kamer` door de naam van je eigen apparaat.

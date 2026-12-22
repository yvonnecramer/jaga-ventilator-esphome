# Schema van de tussenprint

De print doet twee dingen: het stuursignaal van de Jaga meten, en het PWM-signaal van de Atom omzetten naar een stuurspanning van 0 tot ruim 21 V.

## Aansluitingen

| Aansluiting | Contacten | Gaat naar |
| --- | --- | --- |
| K1 Jaga | GND, Jaga-signaal. De 24 V-draad blijft los en geïsoleerd | Een van de twee ventilatoraansluitingen op de Jaga-print, via het JST-XH-kabeltje |
| K2 Ventilator | GND, stuursignaal, 24 V | De ventilatorstekker, op een JST-XH-printconnector |
| K3 Atom | Meting, PWM, GND | G5, G6 en G op de Atom |
| K4 Voeding | 24 V, GND | De groene stekker op de Jaga-print. De voedingsmodule is op de print aan dezelfde 24 V en GND gesoldeerd |

24 V en GND lopen op de print rechtstreeks van K4 naar K2. Daar loopt de volle ventilatorstroom door, dus gebruik daar en voor de twee draden naar de groene stekker draad van minimaal 0,5 mm².

## Schema

Het schema staat ook als getekend circuitdiagram in [schema.pdf](schema.pdf). Dat diagram is gemaakt door een medegebruiker op Tweakers en is gecontroleerd tegen het ontwerp hieronder: de verbindingen en waarden komen overeen.

Bij het lezen van de pdf:

- Bij K3 staat "M5Stack Atom". Bedoeld is de Atom S3 Lite; de pennen G5 en G6 gelden voor dat type.
- De elco's zijn 50 V-typen. C4 hangt aan 24 V en moet minimaal 35 V zijn.
- Bij K4 staat ook de oudere DBH-controller met klemmenblok (bruin = 24 V, zwart = GND). Die variant heb ik zelf niet en is door mij niet getest. Meet daar eerst of de 24 V gelijkspanning is en in standby blijft staan, en of het stuursignaal op de witte ventilatordraad een gelijkspanning per stand is.

Hieronder hetzelfde schema in tekst:

```
METING VAN HET JAGA-SIGNAAL

  Jaga-signaal (K1) ---[ R7 100k ]---+------------------> G5 van de Atom (K3)
                                     |
                                     +---[ R8 10k ]-----> GND
                                     |
                                     +---[ C2 100n ]----> GND


FILTER EN VERSTERKER (LM358, gevoed uit 24 V)

  G6 van de Atom (K3) ---[ R5 10k ]---+-----------------> pen 3 (+ ingang)
      PWM 0 tot 3,3 V                 |
                                      +---[ C1 10u ]----> GND   (plus aan het filterpunt)
                                      |
                                      +---[ R6 1M ]-----> GND

  pen 1 (uitgang) ---[ R4 100R ]------------------------> stuursignaal op K2 (witte draad)
        |
        +---[ R1 10k ]---[ R2 2k2 ]---+-----------------> pen 2 (- ingang)
                                      |
                                      +---[ R3 2k2 ]----> GND

  pen 8 ---> 24 V        pen 4 ---> GND
  pen 5 ---> GND         pen 6 en 7 met elkaar verbonden   (ongebruikte helft)

  C3 100n direct tussen pen 8 en pen 4
  C4 10u tussen 24 V en GND op de print   (plus aan 24 V)


VOEDING

  Groene stekker 24 V ---> K4 ---+---> K2 (24 V naar de ventilatoren)
                                 +---> pen 8 van de LM358
                                 +---> voedingsmodule 24 V naar 5 V ---USB---> Atom
  Groene stekker GND  ---> K4 ---> GND van alles
```

## Uitleg

- **Meting.** De spanningsdeler van 100 kΩ en 10 kΩ deelt het Jaga-signaal door 11. Bij 24 V staat er 2,2 V op de pen, veilig onder de 3,3 V van de Atom. De 100 nF dempt ruis.
- **Filter.** 10 kΩ met 10 µF maakt van het PWM-signaal (10 kHz) een gelijkspanning van 0 tot 3,3 V. De 1 MΩ houdt de uitgang op 0 V als de Atom is losgekoppeld; zonder die weerstand loopt de spanning dan langzaam op.
- **Versterker.** De terugkoppeling (10 kΩ + 2,2 kΩ boven, 2,2 kΩ onder) geeft een versterking van ongeveer 6,5: 3,3 V na het filter wordt 21,6 V op de ventilator. De LM358 komt tot ongeveer 1,4 V onder zijn voeding, dus op 24 V is 21,5 V haalbaar.
- **Uitgang.** De 100 Ω beschermt de opamp. In de stuurdraad loopt minder dan 0,01 A; de ventilatoren krijgen hun vermogen via de rode en zwarte draad.
- **Voeding van de groene stekker.** De 24 V op de ventilatoraansluiting van de Jaga-print valt in standby weg. De groene stekker blijft aan, zodat de Atom online blijft en de ventilatoren ook zonder vraag van de Jaga kunnen draaien.

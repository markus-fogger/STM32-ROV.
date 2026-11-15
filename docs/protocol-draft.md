# USB/UART-komentoprotokolla – luonnos

**Ei vielä toteutettu eikä lopullinen.** Ensin voidaan testata tekstitulosteilla UART-yhteys. Binäärisen protokollan muoto päätetään ennen moottorien varsinaista kauko-ohjausta.

Vähimmäisvaatimukset:

1. Viesteissä tyyppi, versio, pituus, juokseva sekvenssinumero ja eheystarkistus.
2. Erilliset `ARM`, `DISARM`, `SET_THRUST`, `HEARTBEAT` ja `TELEMETRY` -viestit.
3. MCU hylkää virheelliset ja liian vanhat komennot.
4. STM32:n aikakatkaisu pysäyttää ESC-ohjauksen turvalliseen tilaan myös, jos läppäriohjelma jumiutuu.
5. Käsittele HOTASin neutraalialue (deadzone) ja skaalaus selkeästi läppärillä.
6. Tilakone: `BOOT -> DISARMED -> ARMED -> FAULT`, ja vikatilasta paluu vaatii erillisen toimenpiteen.

**Avoin:** aikakatkaisun tarkka millisekuntiarvo sekä ESC:n turvallinen signaalikäyttäytyminen katkotilanteessa. Vahvista kokeellisesti.

# Vaatimukset ja rajaus

## M0–M3: yksi potkuri / työpöytäprototyyppi

- Käytetään STM32G474RE Nucleo -kehityskorttia.
- Lähetetään ESC:lle yhteensopiva PWM-ohjaus turvallisella neutraalilla käynnistystilalla.
- Moottorille erillinen, sulakkeella suojattu ja virtarajoitettu teholähde.
- HOTAS syöttää ohjausarvon läppärille. Läppäri välittää arvon MCU:lle.
- Jos hyväksyttyä komentoa ei kuulu määritellyn aikarajan sisällä, MCU siirtyy neutraaliin/pysäytystilaan (vahvistetaan ESC:n käyttäytyminen testeissä).
- Aseen-/arming-tila vaatii erillisen käyttäjän toiminnon; virrankytkentä ei käynnistä potkuria.
- STM32 lähettää tilan ja mahdolliset virhekoodit läppärille.
- Testaus ei saa vaatia vedenpitävää elektroniikkaa: vain siihen tarkoitettu potkuri veteen.

## Myöhempi 6-potkurinen ROV (ei tämän budjetin hankinta)

- 4 vaakasuuntaista + 2 pystysuuntaista potkuria; suunnittelussa varaus kahdelle lisäpotkurille.
- Syvyys- ja IMU-anturit, vuodon havaitseminen, oman PCB:n virran/jännitteen mittaus.
- Video ja tether-yhteys erillisellä tietokoneella.
- Positiivinen kelluvuus ja riippumaton palautus-/nostoratkaisu.
- Moottorien komennot ja vakaussäätimet STM32:lla.

## Ei vielä

Ei vedenalaista autonomiaa, ei omaa kolmivaihe-ESC:tä, ei syvään veteen tarkoitettua koteloa eikä täyden ROV:n vesitestausta ensimmäisessä prototyypissä.

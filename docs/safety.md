# Turvallisuuskäytännöt – tärkeä osa suunnittelua

- Laadi aina kytkentäkaavio ja tarkista napaisuus ennen virran kytkentää.
- Käytä virtarajoitettua lähdettä ja sopivasti mitoitettua sulaketta moottorin sähkönsyötössä.
- STM32:n GPIO ohjaa ESC:n logiikkatuloa; ESC:n suuri moottorivirta kulkee erillistä reittiä.
- Varmista ESC:n 3,3 V PWM-yhteensopivuus ja oikea neutraalipulssi **sen omasta dokumentaatiosta**.
- Testaa MCU:n käynnistys, reset, ohjelmakatkos, kaapelikatkos ja komentojen aikakatkaisu. Potkuri ei saa yllättäen käynnistyä.
- Tee erillinen helposti saavutettava fyysinen virrankatkaisu. Software STOP tai USB-johdon irrottaminen ei korvaa sitä.
- Kiinnitä potkuri tukevasti; pidä sormet, hiukset ja irtoesineet poissa potkurin läheltä.
- Älä käytä vesivoideltavaa potkuria kuivana, ellei valmistaja nimenomaan salli sitä.
- Vesitestissä pidä verkkovirtalaitteet, avoimet liittimet ja mikrokontrolleri kuivalla; vain siihen tarkoitettu vesitiivis osa veteen.
- Paineenkesto, kotelon tiiveys ja vuotosuojaus on todettava ennen elektroniikan sukeltamista. Varusta ROV positiivisella kelluvuudella ja palautusmahdollisuudella.
- Älä tee ensimmäisiä liikuteltavan ROV:n kokeita syvässä tai virtaavassa vedessä.

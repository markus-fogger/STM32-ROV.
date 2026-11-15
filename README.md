# STM32-ROV

**Status:** suunnittelu / ensimmäiset pöytätestit (ei vielä sukelluskelpoinen)

Oma STM32-pohjainen, HOTAS-ohjattu vedenalainen ROV. Tavoitteena oppia ja toteuttaa itse sulautettu firmware, ohjausalgoritmit, KiCad-piirilevyt ja läppärin ohjausohjelma.

## Tavoite ja rajaus

- **Alkuvaiheen budjetti:** 200–500 €; ei ole kokonaisen kuusipotkurisen ROV:n hinta.
- **Ensimmäinen tekninen tavoite:** STM32 NUCLEO-G474RE ohjaa yhtä kaksisuuntaista ESC:tä ja yhtä vedenalaista potkuria turvallisesti.
- **Seuraava vaihe:** HOTAS-komennot läppäriltä STM32:lle, anturitelemetria ja yhteyskatkon fail-safe.
- **Myöhemmin:** kuusi potkuria, suunnitteluvaraus kahdeksalle; oma STM32G474VET6-piirilevy; kamera, tether ja vedenpitävä kotelo.

> **Turvallisuus:** ensimmäinen prototyyppi on pöytätestilaite. Älä vie elektroniikkaa veteen ennen koteloinnin, suojauksen ja tiiveyden testaamista. Älä syötä moottorivirtaa leipälaudan tai mikrokontrollerin kautta. Vesipotkuria käytetään vain valmistajan sallimissa olosuhteissa.

## Arkkitehtuuri (alustava)

```text
Läppäri / HOTAS
     | USB / UART (pöytätesti)
STM32 NUCLEO-G474RE
     | PWM-ohjaus
Kaksisuuntainen ESC -- suojattu erillinen moottoriteho
     |
1 × BLDC-vesipotkuri

Myöhemmin: läppäri -- tether/Ethernet -- ROV-tietokone -- UART/CAN -- oma STM32 PCB -- 6/8 ESC:t
```

## Aloita tästä

1. Lue [projektin rajaus](docs/requirements.md) ja [turvallisuus](docs/safety.md).
2. Täydennä [komponenttilista](docs/bom.csv) vasta, kun tarkat osat on valittu.
3. Luo STM32CubeIDE:ssä NUCLEO-G474RE-projekti hakemistoon `firmware/stm32/` ja lisää **.ioc** sekä lähdekoodi GitHubiin.
4. Tee LED + UART -testi, sitten PWM-signaalin testi **ilman moottoritehoa**.
5. Testaa vasta sen jälkeen yhteensopivan ESC:n ja potkurin hallittu toiminta; katso [testisuunnitelma](tests/test-plan.md).
6. Kehitä oma HOTAS-ohjelma hakemistoon `software/ground-station/`.

## Projektikansiot

| Kansio | Sisältö |
| --- | --- |
| `firmware/stm32/` | STM32CubeIDE / C, ajastimet, sensorit, turvalogiikka |
| `software/ground-station/` | Läppärin Python- tai C++-ohjausohjelma |
| `hardware/pcb/` | KiCad-kaaviot ja PCB-tiedostot (myöhemmin) |
| `hardware/parts/` | Komponenttien datalehdet ja valmistajalinkit |
| `mechanical/cad/` | Rungon CAD-mallit ja kiinnikkeet |
| `docs/` | Vaatimukset, arkkitehtuuri, päätökset, pinnijako ja BOM |
| `tests/` | Turvalliset testit, tulokset ja mittaukset |

## Välitavoitteet

- [ ] M0: ensimmäinen Nucleo-ohjelma ja UART-viesti
- [ ] M1: mitattu PWM-signaali ja neutraali käynnistys
- [ ] M2: yksi ESC ja potkuri, rajattu teho, pysäytys testattu
- [ ] M3: HOTAS → läppäri → STM32 ja katkoksen fail-safe
- [ ] M4: IMU-data ja telemetria
- [ ] M5: ensimmäinen KiCad-adapterikortti / myöhemmin oma MCU-PCB
- [ ] M6: ROV:n mekaaninen suunnitelma ja tiiveyden testaus

## Dokumentaatio ja päätökset

- [Vaatimukset](docs/requirements.md)
- [Järjestelmäarkkitehtuuri](docs/architecture.md)
- [Rakennusjärjestys](docs/roadmap.md)
- [Suunnittelupäätökset](docs/decisions.md)
- [Testisuunnitelma](tests/test-plan.md)

## Ohjelmistot

STM32CubeIDE · KiCad · Git · Python (esim. pygame ja pyserial myöhemmin) · FreeCAD

## Lisenssi

Lisenssiä ei ole vielä päätetty. Julkisessa repositoriossa näkyvä lähdekoodi ei automaattisesti ole vapaasti uudelleenkäytettävissä. Päätä ohjelmiston ja laitteiston lisenssit erikseen ennen avointa julkaisua.

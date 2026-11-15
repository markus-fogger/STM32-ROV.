# Suunnittelupäätökset (päivitä, kun päätös varmistuu)

## ADR-001: STM32G474-perhe
- **Tila:** alustava
- **Valinta:** NUCLEO-G474RE ensimmäiseen firmwarekehitykseen.
- **Perustelu:** ajastimet, ADC, UART/CAN, perehdytys omaan piirilevyyn.
- **Myöhempi:** STM32G474VET6 on mahdollinen 100-pinninen lopullinen piiri. Ei vielä lukittu.
- **Huomio:** RET6:n ja VET6:n fyysiset pinninumerot poikkeavat; tarkista datalehti ja CubeMX ennen PCB:tä.

## ADR-002: Valmis kaksisuuntainen ESC ensin
- **Tila:** valittu alkuvaiheeseen
- **Perustelu:** opitaan ohjausjärjestelmä ennen suurivirtaisen kolmivaihe-elektroniikan suunnittelua.
- **Myöhempi:** oman ESC:n suunnittelu omana alaprojektina.

## ADR-003: Testipöytä ennen vesikelpoista runkoa
- **Tila:** valittu alkuvaiheeseen
- **Perustelu:** 200–500 € budjetti; vältetään yhden suuren epäonnistuvan kokoonpanon riski.

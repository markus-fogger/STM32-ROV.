# Järjestelmäarkkitehtuuri (alustava)

```text
                YLÄPUOLI / TESTIPÖYTÄ
       HOTAS --> tietokoneen ohjausohjelma
                      |
                   USB/UART
                      |
                   STM32 MCU
                      |  PWM + signaalimaa
                      v
                     ESC <--- suojattu moottorin teholähde
                      |
                vedenalainen BLDC-potkuri

TULEVA ROV:
HOTAS -> läppäri -> Ethernet/tether -> pieni ROV-tietokone
                                         |
                                       UART/CAN
                                         |
                                    oma STM32 PCB
                              /     |       |      \
                           ESC:t   IMU   paine   vuotoanturit
```

## Vastuunjako

**Läppäri:** HOTAS-luku, käyttöliittymä, arming-komento, lokit.

**ROV-tietokone (myöhemmin):** videokuva, tether-verkko, läppärin ja STM32:n välinen tiedonsiirto.

**STM32:** komentojen validointi, yhteyden aikakatkaisu, moottorien ohjaukset, anturit, turvalogiikka ja myöhemmin PID-säätimet.

**ESC:** varsinainen BLDC-moottorin tehoelektroniikka. STM32 ei koskaan syötä moottorin päävirtaa.

## Avoimet valinnat

1. Potkurin ja ESC:n tarkka malli ja ohjaussignaalin jännite/protokolla.
2. Ensimmäisen UART-yhteyden toteutus ja käytettävä STM32-pinni Nucleo-kortilla.
3. Lopullinen 100-pinninen STM32G474VET6 ja sen tarkka pinmap.
4. Akun jännite, virranrajoitukset, sulakkeet ja vedenpitävä kotelo.

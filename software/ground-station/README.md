# Ground station / HOTAS

Läppärillä toimiva oma ohjausohjelma. Aluksi voit käyttää Pythonia, esim. `pygame` (HOTAS) ja `pyserial` (USB/UART), kun riippuvuudet ja laite on valittu.

Suunniteltu käsittely: käynnistys `DISARMED`-tilassa; HOTAS-deadzone; arming erillisellä komennolla; viestit sekvenssinumerolla; tilatiedot ja loki; hätäpysäytyspainike **ei korvaa** fyysistä virrankatkaisua.

Älä oleta HOTASin akseleiden numeroita: tee ne myöhemmin asetettaviksi `config.example.json`-mallista.

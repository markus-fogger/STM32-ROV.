# STM32 firmware

Luo tähän **STM32CubeIDE**-projekti käytetylle Nucleo-kortille. Alkuvaiheen kohde: STM32G474RE.

Tallenna Gitin alle lähdekoodi sekä CubeMX `.ioc` ja tarvittavat IDE-projektiasetukset. Älä tallenna `Debug/`, `Release/` tai väliaikaisia käännöstuotteita.

Virstanpylväät: LED -> UART -> PWM-neutraali -> ESC-rajattu ohjaus -> komentojen aikakatkaisu -> IMU.

Kun sovelluskoodi kasvaa, eriytä se CubeMX:n generoimasta oheislaitealustuksesta. Suunniteltuja moduuleja: `motor_control`, `command_parser`, `safety`, `imu`, `telemetry`.

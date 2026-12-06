# Hardware e ligações de bancada

| Componente | Estado em 6 de dezembro de 2026 |
|---|---|
| ESP32 e placa de bornes | Montagem em bancada com cabo USB ligado e LED visível |
| OLED I²C | Mostrou data, hora e leituras ambientais |
| RTC DS3231 | Data e hora apresentadas durante o ensaio. Retenção após corte de energia por verificar |
| BME280 | Módulo de substituição com primeira leitura plausível. Precisão e estabilidade por verificar |
| Duas DS18B20 | Integração pendente nesta montagem |
| microSD | Revalidação pendente nesta montagem. O GPIO 17 para CS foi registado como validado no hardware de julho |
| HX711 e células de carga | Fase seguinte |

O mapa abaixo é uma referência do código versionado. A pinagem e a alimentação usadas em dezembro devem ser conferidas na bancada e nos sketches originais.

| Ligação | Referência do código no repositório |
|---|---|
| I²C do OLED, RTC e BME280 | SDA GPIO 21 e SCL GPIO 22 |
| Endereço do OLED | `0x3C` no teste isolado |
| Endereço do BME280 | O teste isolado tenta `0x76` e depois `0x77` |
| OneWire das DS18B20 | GPIO 4 no firmware histórico |
| SPI do microSD | CS GPIO 17 na [revisão de julho](https://github.com/patricia-sousa-silva/apiario-tech/commit/e5b7370977b78691fec74ee3614b201572f87622) |

O OLED mostra as marcações GND, VCC, SCL e SDA nas fotografias. O percurso de alguns fios está oculto. Antes de reproduzir a montagem, confirmar GPIO, tensão medida, endereço I²C de cada módulo e correspondência física nos bornes.

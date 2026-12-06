# Firmware de testes em bancada

Os sketches abaixo já estavam versionados na revisão de julho. Podem ser usados como referência para repetir testes isolados. A correspondência com os três ficheiros carregados no ESP32 a 5 e 6 de dezembro permanece por confirmar.

| Área | Sketch versionado |
|---|---|
| OLED e estados simulados | [test_oled](test_oled/test_oled.ino) |
| Data e hora do RTC | [test_rtc](test_rtc/test_rtc.ino) |
| Leituras ambientais | [test_bme280](test_bme280/test_bme280.ino) |
| Temperatura nos ninhos | [test_ds18b20](test_ds18b20/test_ds18b20.ino) |
| Cartão microSD | [test_microsd](test_microsd/test_microsd.ino) |
| Balança | [test_hx711](test_hx711/test_hx711.ino) |

O OLED fotografado a 6 de dezembro apresenta simultaneamente relógio e três leituras ambientais. O sketch isolado de OLED na tabela mostra estados e valores simulados. A fotografia não permite identificar o código carregado.

Quando os três ficheiros de dezembro estiverem disponíveis, preservar o conteúdo e os nomes originais com a respetiva data e origem. Registar o modelo de placa selecionado no Arduino IDE, versões do pacote ESP32 e das bibliotecas, pinos, endereços I²C e teste a que corresponde cada ficheiro. O [registo da bancada](../../docs/06-registo-de-testes.md) reúne os resultados já disponíveis.

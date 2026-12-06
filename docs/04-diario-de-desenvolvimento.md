# Diário de desenvolvimento

## 5 de dezembro de 2026

A passagem do ESP32 da breadboard para a placa de bornes marcou o início da montagem do primeiro protótipo destinado ao apiário. A validação começou em bancada. O Arduino IDE foi configurado no novo computador para o teste do OLED. O funcionamento inicial do ecrã foi reportado na conversa de acompanhamento.

## 6 de dezembro de 2026

O RTC DS3231 e o BME280 foram integrados na bancada com o OLED. A montagem de dezembro mostrou data, hora, temperatura, humidade e pressão no ecrã. O primeiro BME280 tinha apresentado cerca de 719 a 800 hPa na configuração anterior. O funcionamento foi restabelecido depois de trocar o módulo e passar para a placa de bornes. Como mudaram duas condições, a causa da anomalia ficou por isolar.

Os [resultados e fotografias](06-registo-de-testes.md) e o [inventário de bancada](05-hardware-e-ligacoes.md) registam o que ficou demonstrado. A próxima sessão começa pelas duas DS18B20. Seguem-se o microSD na montagem atual e um ensaio integrado de 48 horas. A balança com HX711 fica para a fase seguinte.

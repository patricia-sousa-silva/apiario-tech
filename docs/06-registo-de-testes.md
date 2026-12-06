# Registo de testes de bancada

| Data | Área | Resultado e validação em falta |
|---|---|---|
| 05/12/2026 | ESP32 e placa de bornes | Funcionamento inicial reportado após substituir a breadboard. Reinícios repetidos por testar (HW-001). |
| 05/12/2026 | OLED | Teste inicial de visualização reportado como funcional. Apresentação de falhas por testar (HW-005). |
| 06/12/2026 | RTC DS3231 | Data e hora visíveis no OLED. Acerto, precisão e retenção após corte de energia por testar (HW-004). |
| 06/12/2026 | BME280 | Leitura inicial plausível na montagem integrada. Resposta controlada, precisão e estabilidade prolongada por testar (HW-002). |

## Leituras de 6 de dezembro

| Fonte | Hora exibida | Temperatura | Humidade | Pressão |
|---|---|---:|---:|---:|
| Registo da conversa | Sem hora registada | 19,6 °C | 54% | 1027,6 hPa |
| Fotografia de detalhe do OLED | 12:09:26 | 19,9 °C | 53,1% | 1027,5 hPa |
| Fotografia geral com o OLED legível | 12:23:19 | 23,1 °C | 50,4% | 1027,4 hPa |

As horas são as mostradas no ecrã em `06/12/26`. A sua correspondência com a hora real de captura e as condições ambientais de cada leitura ficam por confirmar. A comparação com um instrumento de referência e o registo série também estão pendentes.

## Evidência fotográfica

- [OLED ligado com os módulos na bancada](evidencias/2026-12-06/oled-e-modulos.webp) — cópia intacta de `WhatsApp Image 2026-12-06 at 20.16.42 (2).webp`.
- [ESP32 na placa de bornes, cablagem e módulo RTC parcialmente visível](evidencias/2026-12-06/placa-de-bornes.webp) — cópia intacta de `WhatsApp Image 2026-12-06 at 20.16.42 (1).webp`.

Foram selecionadas duas fotografias sem mãos. As duas transcrições da tabela provêm de outros originais da mesma série, arquivados com a documentação local. A resolução e o ângulo limitam a verificação de ligações e valores nas imagens selecionadas.

## INC-001 — Pressão anómala no primeiro BME280

Na montagem anterior foram reportados valores de aproximadamente 719 a 800 hPa. Após substituir o módulo e usar a placa de bornes, o registo do ensaio indicou 1027,6 hPa. Defeito no sensor, soldaduras deficientes e maus contactos são hipóteses ainda abertas. Se for necessário isolar a causa, repetir o teste com ambos os módulos na mesma montagem, mantendo ligações, alimentação, software e condições de ensaio.

## Ensaios pendentes

1. Identificar as duas DS18B20 pelo endereço físico, associá-las a cada ninho e confirmar leitura simultânea.
2. Revalidar o microSD isoladamente na placa de bornes. Confirmar criação, escrita, leitura e recuperação após reinício.
3. Executar o ensaio integrado de 48 horas após a validação isolada. Antes de iniciar, fixar cadência, tolerâncias e critérios para falhas, reinícios e perda de registos.

O [inventário do firmware de testes](../firmware/tests/README.md) indica os sketches disponíveis e as lacunas na recuperação dos ficheiros de dezembro.

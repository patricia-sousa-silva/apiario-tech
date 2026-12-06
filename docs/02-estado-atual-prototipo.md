# Estado atual do protótipo

| Campo | Valor |
|---|---|
| Documento | Estado atual do protótipo |
| Versão | 0.2.0 |
| Estado | Validação inicial em bancada |
| Responsável | Patrícia Silva |
| Data de referência | 6 de dezembro de 2026 |

## 1. Finalidade

A 5 de dezembro de 2026 começou a montagem do primeiro protótipo destinado ao apiário, com a passagem da breadboard para a placa de bornes. Os resultados desta fase dizem respeito à bancada. A instalação e os ensaios no terreno estão previstos para uma etapa posterior. O [registo de testes de dezembro](06-registo-de-testes.md) reúne os resultados, as fotografias e o incidente do primeiro BME280.

O seu objetivo é separar claramente:

- o que já foi confirmado por teste;
- o que existe fisicamente, mas ainda não está estabilizado;
- o que necessita de nova verificação;
- o que ainda não foi implementado.

Nenhum item marcado como “a validar” deverá ser tratado como concluído sem uma evidência de teste.

## 2. Contexto do piloto

- **Número inicial de colmeias:** duas.
- **Controlador principal:** ESP32.
- **Alimentação disponível:** painel solar, controlador e bateria.
- **Conectividade permanente:** não disponível nesta fase.
- **Estratégia inicial de dados:** armazenamento local e importação por CSV.

## 3. Inventário de hardware

| Componente | Finalidade | Estado documental |
|---|---|---|
| ESP32 e placa de bornes | Controlador do protótipo e ligação dos módulos | Montagem em bancada funcional no teste inicial; revisão da placa a registar |
| BME280 | Temperatura, humidade e pressão exteriores | Módulo de substituição com valores plausíveis; precisão e estabilidade por validar |
| 2 × DS18B20 | Temperatura no ninho de cada colmeia | Disponíveis; integração simultânea a confirmar |
| OLED I2C | Visualização local | Data, hora e leituras visíveis em bancada; estados de falha e estabilidade por testar |
| RTC DS3231 | Data e hora durante funcionamento offline | Data e hora apresentadas; retenção e precisão a confirmar |
| Módulo microSD | Armazenamento local de telemetria | CS em GPIO 17 validado no hardware de julho; ensaio na montagem de dezembro pendente |
| Cartão microSD | Suporte de armazenamento | Capacidade, formatação e compatibilidade a registar |
| HX711 | Conversão do sinal das células de carga | Disponível; integração e calibração pendentes |
| Células de carga | Medição do peso | Disponíveis; quantidade, capacidade e montagem final a documentar |
| Painel solar | Produção de energia | Disponível no apiário; características a registar |
| Controlador solar | Gestão da carga | Disponível; modelo e configuração a registar |
| Bateria | Alimentação durante ausência de sol | Disponível; tipo, capacidade e estado a registar |
| Cabos, caixas e conectores | Montagem e proteção | Configuração definitiva ainda não fechada |

## 4. Estado do firmware

O repositório inclui [firmware modular](../firmware/apiario_tech/) e [sketches de teste](../firmware/tests/). A versão exata carregada a 5 e 6 de dezembro está por recuperar.

| Área | Estado atual | Ação necessária |
|---|---|---|
| Arranque do ESP32 | Algum software já executado no protótipo | Recolher o código atual e confirmar placa/configuração |
| BME280 | Leituras plausíveis com o módulo de substituição | Testar resposta a mudanças controladas e comparar com referência |
| DS18B20 | Hardware previsto para duas colmeias | Confirmar endereços, pino, resolução e leitura simultânea |
| OLED | Utilizado para apresentação local | Definir e testar os estados normal, aviso e erro |
| RTC DS3231 | Data e hora visíveis no OLED em dezembro | Confirmar acerto, bateria e recuperação após reinício |
| microSD | Teste dedicado e correção de CS versionados | Revalidar isoladamente na montagem de dezembro |
| CSV | Firmware e contrato de telemetria versionados | Validar saída real depois de estabilizar microSD e RTC |
| HX711 e peso | Ainda não estabilizado | Montar, calibrar e testar uma balança completa |
| Comunicação remota | Não implementada | Manter fora do firmware base até o fluxo local estar estável |
| Gestão de erros | Não documentada | Definir códigos/estados de erro por componente |
| Gestão de energia | Não documentada | Medir consumo antes de definir modos de poupança |

## 5. Problemas e incertezas conhecidos

### 5.1 microSD

O histórico inclui falhas de integração e uma correção de CS para GPIO 17 validada no hardware de julho. Na montagem de dezembro, começar pelo [teste isolado](../firmware/tests/test_microsd/test_microsd.ino) e confirmar a leitura do ficheiro após escrita e reinício.

Devem ser registados:

- modelo do módulo;
- tensão de funcionamento;
- pinos SPI utilizados;
- tipo, capacidade e formatação do cartão;
- mensagem completa apresentada no monitor série;
- resultado com outro cartão, quando disponível;
- resultado do teste mínimo sem os restantes sensores.

### 5.2 BME280

O primeiro módulo apresentou pressão anómala. As leituras ficaram plausíveis após trocar o módulo e substituir a breadboard pela placa de bornes. A causa original continua por confirmar. Ver [INC-001 e os resultados observados](06-registo-de-testes.md#inc-001--pressão-anómala-no-primeiro-bme280).

### 5.3 Ausência de inventário técnico completo

Ainda não estão registados de forma centralizada:

- modelos exatos dos módulos;
- esquema e pinos usados;
- versões das bibliotecas;
- versão do ambiente de desenvolvimento;
- código mais recente;
- exemplos reais de saída do monitor série;
- confirmação do percurso dos fios visíveis nas fotografias;
- resultados e duração dos testes já efetuados.

Estes dados serão recolhidos sem assumir que a montagem atual é a definitiva.

## 6. Ordem de estabilização acordada

1. recuperar e versionar o código existente;
2. testar individualmente ESP32, BME280, DS18B20, OLED e RTC;
3. resolver e validar o microSD com um teste mínimo;
4. integrar sensores, RTC, OLED e gravação local;
5. executar um teste contínuo de bancada;
6. montar e calibrar uma balança completa com HX711;
7. repetir o teste integrado incluindo o peso;
8. apenas depois fechar a montagem física definitiva.

## 7. Plano mínimo de validação em bancada

| ID | Teste | Critério de aceitação | Estado |
|---|---|---|---|
| HW-001 | Arranque e reinício do ESP32 | Arranca repetidamente sem intervenção manual | Por executar |
| HW-002 | Leitura do BME280 | Produz novas leituras e reage a alteração ambiental | Leitura inicial plausível; resposta controlada pendente |
| HW-003 | Duas sondas DS18B20 | As duas são identificadas e lidas sem troca de colmeia | Por executar |
| HW-004 | RTC após corte de energia | Mantém data/hora dentro da tolerância definida | Data e hora visíveis; corte de energia por testar |
| HW-005 | OLED | Apresenta leitura e falha de sensor de forma distinta | Visualização funcional; estado de falha por testar |
| HW-006 | Escrita no microSD | Cria, escreve, fecha e lê ficheiro em reinícios sucessivos | Por executar |
| HW-007 | CSV | Cada linha respeita o formato e possui data/hora válida | Por executar |
| HW-008 | Sensor ausente | O sistema continua e regista o erro sem inventar valor | Por executar |
| HW-009 | Falha durante escrita | O ficheiro continua utilizável após recuperação | Por executar |
| HW-010 | Balança/HX711 | Mede cargas conhecidas dentro da tolerância definida | Por executar |
| HW-011 | Teste contínuo | Funciona durante 48 horas com os critérios acordados antes do ensaio | Por executar |

As tolerâncias e a frequência de leitura do teste contínuo serão definidas antes da execução.

## 8. Evidências a guardar

Para cada teste deverão ser guardados, quando aplicável:

- versão do firmware e identificador do commit;
- data, duração e responsável;
- montagem e esquema utilizados;
- configuração das bibliotecas;
- saída integral do monitor série;
- ficheiros CSV produzidos;
- fotografias relevantes;
- resultado esperado e resultado observado;
- conclusão: aprovado, reprovado ou inconclusivo;
- problema criado para qualquer falha encontrada.

As evidências volumosas ou que contenham credenciais não devem ser adicionadas diretamente ao repositório sem revisão.

## 9. Critério de conclusão da fase de consolidação

A fase 0 ficará concluída quando:

- o código mais recente estiver no repositório;
- todos os componentes estiverem identificados;
- existir um esquema de ligações correspondente ao código;
- as bibliotecas e versões estiverem registadas;
- os testes já realizados tiverem estado e evidência;
- os problemas conhecidos estiverem reproduzidos e descritos;
- estiver definida a configuração de bancada usada no início da fase 1.

## 10. Histórico do documento

| Versão | Data | Alteração |
|---|---|---|
| 0.1.0 | 21-07-2026 | Criação do inventário técnico inicial |
| 0.2.0 | 06-12-2026 | Resultados iniciais com placa de bornes, OLED, RTC e BME280 |

# Apiário Tech

> Plataforma IoT para monitorização e gestão de apiários, concebida para transformar leituras recolhidas nas colmeias em informação útil, histórico, alertas e registos de intervenção.

- **Estado do projeto:** montagem e validação em bancada do primeiro protótipo destinado ao apiário
- **Versão documental:** 0.2.0
- **Última atualização:** 6 de dezembro de 2026

## Visão geral

O Apiário Tech pretende apoiar o acompanhamento das colmeias através da recolha periódica de dados ambientais e operacionais. O sistema deverá funcionar num contexto de campo, com alimentação por energia solar e possibilidade de ausência temporária de ligação à Internet.

O projeto inclui três componentes principais:

1. **Firmware:** executado no ESP32 para leitura, validação e armazenamento da telemetria.
2. **Backend:** API, regras da aplicação e persistência dos dados.
3. **Plataforma web:** gestão de apiários e colmeias, consulta de dados, alertas e intervenções.

## Objetivos

- acompanhar o estado atual e a evolução das colmeias;
- reduzir a dependência de visitas exclusivamente para recolha de informação;
- guardar um histórico fiável das leituras e intervenções;
- detetar situações anómalas através de alertas simples;
- criar uma base técnica evolutiva para comunicação remota e funcionalidades inteligentes.

## MVP

A primeira versão utilizável deverá permitir:

- criar contas de utilizador e controlar o acesso;
- registar apiários e colmeias;
- importar leituras produzidas pelo ESP32 em ficheiro CSV;
- preparar a receção futura das mesmas leituras através de uma API;
- consultar o estado atual, o histórico e gráficos;
- configurar e visualizar alertas básicos;
- registar inspeções, alimentação, tratamentos e observações.

O reconhecimento da Vespa velutina e outras funcionalidades de inteligência artificial não fazem parte do MVP inicial.

## Protótipo físico

A 5 de dezembro de 2026, o ESP32 passou da montagem experimental em breadboard para uma placa de bornes. Com esta mudança começou a montagem do primeiro protótipo destinado a ser instalado no apiário.

A 6 de dezembro, o OLED apresentou a data e a hora do RTC DS3231 e as leituras ambientais do BME280. Seguem-se os ensaios de bancada com as duas DS18B20, a revalidação do microSD e um teste integrado de 48 horas. A balança com HX711 fica para a fase seguinte. A instalação no terreno, com alimentação solar e bateria, está prevista para o piloto.

O estado de integração e os pontos que ainda necessitam de validação estão registados em [Estado atual do protótipo](docs/02-estado-atual-prototipo.md).

## Arquitetura inicial

```mermaid
flowchart TD
    S["Sensores"] --> E["ESP32"]
    E --> L["Armazenamento local / CSV"]
    L --> A["Backend e base de dados"]
    E -. "Comunicação futura" .-> A
    A --> W["Plataforma web"]
```

O formato da telemetria será comum à importação de CSV e ao envio automático futuro, evitando a duplicação de regras e formatos.

## Organização prevista

```text
apiario-tech/
├── docs/          Documentação funcional e técnica
├── firmware/      Código executado no ESP32
├── backend/       API e regras da aplicação
├── frontend/      Plataforma web
├── database/      Modelo e scripts da base de dados
└── tests/         Testes automatizados e evidências de validação
```

As pastas de implementação serão criadas à medida que cada componente for iniciado, evitando ficheiros vazios apenas para representar diretórios.

## Documentação

- [Visão e âmbito](docs/01-visao-e-ambito.md)
- [Estado atual do protótipo](docs/02-estado-atual-prototipo.md)
- [Contrato de telemetria](docs/03-contrato-telemetria.md)
- [Diário de desenvolvimento](docs/04-diario-de-desenvolvimento.md)
- [Hardware e ligações de bancada](docs/05-hardware-e-ligacoes.md)
- [Registo de testes e evidência fotográfica](docs/06-registo-de-testes.md)
- [Firmware de testes](firmware/tests/README.md)
- [Inventário do firmware original](firmware/legacy/README.md)

## Próximos marcos

1. inventariar o hardware, o código e as ligações existentes;
2. estabilizar BME280, DS18B20, OLED, RTC e microSD;
3. testar e calibrar uma balança completa com HX711;
4. definir o contrato de telemetria e o formato CSV;
5. implementar o primeiro percurso completo: ESP32 → CSV → base de dados → dashboard;
6. testar o sistema nas duas colmeias durante um período prolongado.

## Segurança

Credenciais, palavras-passe, chaves de API, dados de acesso à rede e outros segredos nunca deverão ser guardados no repositório. O controlo de acesso, a validação dos dados, os registos de auditoria e as cópias de segurança serão tratados desde o início do desenvolvimento.

## Licença

Ainda não foi atribuída uma licença ao projeto. Até existir uma decisão formal, a ausência de licença não autoriza a cópia, alteração ou distribuição do conteúdo.

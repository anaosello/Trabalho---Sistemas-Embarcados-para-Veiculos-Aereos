# Trabalho Final — Sistemas Embarcados para Veículos Aéreos

Este repositório contém o trabalho final da disciplina de Sistemas Embarcados para Veículos Aéreos da Escola de Engenharia de São Carlos (EESC-USP). A partir do [repositório-base](https://github.com/arthurUsp/Trabalho---Sistemas-Embarcados-para-Veiculos-Aereos) disponibilizado pelo professor, realizamos alterações nos códigos originais, organizadas de acordo com as contribuições de cada integrante do grupo.

O código-base é o firmware YMFC-AL de um quadricóptero com Arduino Uno.

## Integrantes

| Grupo | Integrante | Nº USP |
|---|---|---|
| AO | Ana Carolina Saggioratto Osello | 13683104 |
| AP | Ayrton Gabriel Bravo Pita | 15441914 |
| E | Esther Vieira Parise Bianchini | 15636362 |
| H | Hugo Ayello Paura | 15575883 |

Cada integrante é responsável pelas contribuições do seu grupo; a autoria de cada commit está registrada no histórico do Git.

## Contribuições

| Grupo | Área de contribuição | Documentação |
|---|---|---|
| AO | Instrumentação e sensores | [Contribuições](docs/AO.md) |
| AP | Organização do código de controle | [Contribuições](docs/AP.md) |
| E | Receptor e monitoramento da bateria | [Contribuições](docs/E.md) |
| H | Arquitetura embarcada | [Contribuições](docs/H.md) |

## Estrutura do projeto

- `YMFC-AL_setup.ino`: configura receptor e giroscópio e grava a EEPROM.
- `YMFC-AL_esc_calibrate.ino`: calibra os ESCs e testa sensores e motores.
- `YMFC-AL_Flight_controller.ino`: controlador de voo.
- `tests/receiver_diagnostics/`: diagnóstico independente do receptor, com dados simulados.

## Compilação

Cada sketch é compilado separadamente para Arduino Uno, a partir de uma pasta com o mesmo nome do arquivo:

```
arduino-cli compile --fqbn arduino:avr:uno YMFC-AL_setup
arduino-cli compile --fqbn arduino:avr:uno tests/receiver_diagnostics
```

Para executar o diagnóstico, grave-o sozinho e abra o monitor serial a 57600 bps.

## Resultados

Compilação com Arduino AVR Boards 1.8.8 (`main` original e `develop` final):

| Sketch | Flash original | Flash final | SRAM original | SRAM final |
|---|---:|---:|---:|---:|
| Flight_controller | 12374 B | 12554 B | 495 B | 501 B |
| setup | 19890 B | 20680 B | 515 B | 532 B |
| esc_calibrate | 13042 B | 13444 B | 1106 B | 1114 B |
| receiver_diagnostics | — | 4590 B | — | 506 B |

Os sketches são programas independentes; seus valores não se somam. As alterações também foram conferidas por análise do código e cálculos numéricos.

## Testes físicos no drone (27/11/2026)

Em 27/11/2026, o grupo foi ao Aerotechlab da EESC-USP para testar os códigos em um quadricóptero real, com o auxílio do monitor João Pedro.

### Montagem

Fizemos as principais conexões do drone no Arduino Uno:

- **ESCs:** pinos D4 a D7. O ESC 1 aciona o motor dianteiro direito, o ESC 2 o traseiro direito, o ESC 3 o traseiro esquerdo e o ESC 4 o dianteiro esquerdo.
- **Receptor:** canais 1 a 4 nos pinos D8 a D11.
- **MPU-6050:** I²C, com SDA no pino A4 e SCL no pino A5.
- **LED de alerta:** pino D12, com resistor.
- **Bateria:** alimenta os ESCs. A tensão é medida no pino A0 por um divisor de tensão.
- **Alimentação:** receptor e MPU-6050 no 5 V do Arduino, com GND comum.

<p align="center"><img src="docs/img/drone-montado.jpeg" width="380" alt="Quadricóptero montado com Arduino Uno, ESCs, motores e MPU-6050"></p>

### Compilação

Todos os códigos compilaram sem erros e foram gravados no Arduino Uno. O setup ocupou 20680 bytes de Flash e 532 bytes de SRAM, os mesmos valores da tabela de resultados.

<p align="center"><img src="docs/img/drone-computador.jpeg" width="560" alt="Drone conectado ao computador com o setup compilado"></p>

### Leitura do MPU-6050

Para verificar o sensor, acrescentamos ao controlador de voo um trecho que mostra no monitor serial, a cada 500 ms, os valores brutos do acelerômetro, do giroscópio e da temperatura. As leituras variaram ao longo do teste. A temperatura bruta (−4260) corresponde a cerca de 24 °C pela fórmula do datasheet, o que confirmou a comunicação com o sensor. O trecho ficou comentado no `YMFC-AL_Flight_controller.ino`.

<p align="center"><img src="docs/img/leituras-mpu.jpeg" width="700" alt="Valores do MPU-6050 no monitor serial"></p>

### Execução do setup

O `YMFC-AL_setup.ino` passou pelas verificações do I²C e do receptor, além da busca e da calibração do giroscópio. A identificação dos eixos do giroscópio deu erro no início, mas funcionou depois que giramos o MPU nos três eixos. Na verificação final, porém, o setup sempre terminava com o ERROR 6. Esse erro indica que um dos quatro canais do receptor não foi detectado durante os movimentos dos sticks, e ele impede a gravação da EEPROM. Por isso, o teste parou nessa etapa, e os motores não chegaram a ser acionados.

<p align="center"><img src="docs/img/teste-controle.jpeg" width="380" alt="Configuração do rádio durante o setup"></p>

A causa do ERROR 6 ainda não foi identificada. Mesmo com o throttle centralizado durante o registro do centro dos sticks, o erro se repetiu. Como a lógica dessa etapa é a mesma do código original, a suspeita recai sobre a configuração do rádio ou o procedimento de movimentação dos sticks. Em uma próxima tentativa, o objetivo é anotar os valores mostrados no monitor serial em cada etapa, para identificar qual canal deixou de ser detectado, e depois seguir para a calibração dos ESCs e o teste do controlador de voo.

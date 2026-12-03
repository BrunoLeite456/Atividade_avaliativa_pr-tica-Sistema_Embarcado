# Cuidador de Plantas — Sistema de Monitoramento com Arduino

## Integrantes

- Nickolas de Carlos Lamin
- Bruno Ricardo Leite

## Objetivo

Desenvolver um sistema embarcado com Arduino Uno para monitorar a umidade do solo, a luminosidade do ambiente e a distância de objetos próximos à planta.

O sistema sinaliza as condições por meio de um LED RGB e de um buzzer.

## Componentes

- 1 Arduino Uno
- 1 sensor de umidade do solo
- 1 sensor de luminosidade LDR
- 1 sensor ultrassônico HC-SR04
- 1 LED RGB (cátodo comum)
- 1 buzzer/piezo
- Resistores para o LED RGB e para o divisor de tensão do LDR (10 kΩ e 300 Ω)
- Protoboard e jumpers
- Cabo USB

## Funcionamento

O Arduino faz leituras a cada 500 ms e escreve os valores no Monitor Serial (9600 baud). A sinalização segue esta ordem de prioridade:

| Prioridade | Condição | LED RGB | Buzzer |
|---|---|---|---|
| 1 | Objeto a menos de 20 cm | Vermelho | Toca 1500 Hz |
| 2 | Solo seco (leitura do solo > 650) | Amarelo (vermelho + verde) | Toca 1000 Hz |
| 3 | Pouca luz (leitura do LDR < 350) | Azul | Desligado |
| 4 | Nenhuma das anteriores | Verde | Desligado |

Os limites (`LIMITE_OBJETO_PERTO_CM`, `LIMITE_SOLO_SECO` e `LIMITE_POUCA_LUZ`) estão no início do código e devem ser calibrados de acordo com os sensores e a montagem.

## Ligações

| Componente | Pino Arduino |
|---|---|
| Sensor de solo — SIG/AO | A0 |
| LDR — ponto central do divisor | A1 |
| HC-SR04 — TRIG | D13 |
| HC-SR04 — ECHO | D12 |
| Buzzer — positivo | D10 |
| LED RGB — vermelho | D7 |
| LED RGB — verde | D6 |
| LED RGB — azul | D5 |
| GND dos componentes | GND comum |

O LED RGB deve usar resistores limitadores de corrente. O esquema de montagem, feito no Tinkercad, está abaixo e na pasta `docs/`.

### Esquema de montagem

![Esquema de montagem no Tinkercad](docs/esquema.png)

## Custo estimado

| Item | Valor estimado |
|---|---:|
| Arduino Uno | R$ 45,00 |
| Sensor de umidade do solo | R$ 8,00 |
| LDR e resistor | R$ 1,00 |
| HC-SR04 | R$ 12,00 |
| LED RGB | R$ 2,00 |
| Buzzer/piezo | R$ 3,00 |
| Protoboard | R$ 20,00 |
| Resistores | R$ 2,00 |
| Jumpers | R$ 10,00 |
| **Total** | **R$ 103,00** |

Os valores são aproximados e podem mudar de acordo com a loja e a marca dos componentes.

## Como abrir e rodar

1. Abra o arquivo `src/monitoramento_planta.ino` na Arduino IDE.
2. Selecione a placa **Arduino Uno** e a porta USB correta.
3. Envie o código para a placa.
4. Abra o Monitor Serial em 9600 baud para ver as leituras.

## Arquivos

- `src/monitoramento_planta.ino`: código do Arduino.
- `docs/esquema.png`: esquema de montagem feito no Tinkercad.
- `imagens/`: fotos ou GIFs da montagem e dos testes.

## Fotos e GIFs

Simulação do sistema no Tinkercad:

![Simulação no Tinkercad](imagens/simulacao.gif)

Adicionar depois da montagem física:

- Foto da montagem
- Sistema funcionando

## Testes

Registrar aqui os testes feitos, as leituras observadas e os limites escolhidos para classificar o solo seco, a baixa luminosidade e a proximidade de objetos.

# Progresso do projeto

> Este arquivo é a memória do projeto entre sessões do Claude Code. O Claude o consulta no início de cada sessão e o atualiza sempre que um checkpoint é aprovado, uma compra é feita ou uma decisão é tomada.

## Estado atual

- **Fase corrente:** Fase 0 — Preparar o Raspberry Pi (não iniciada)
- **Última atualização:** 2026-07-21

## Checkpoints das fases

| Fase | Descrição | Checkpoint | Status |
|---|---|---|---|
| 0 | Preparar o Raspberry Pi | SSH funcionando + LED piscando por comando | ⬜ pendente |
| 1 | Ler temperatura e umidade | 2 sensores lendo, calibrados contra termômetro de referência | ⬜ pendente |
| 2 | Ligar/desligar aquecedor | Comando manual liga e desliga o PTC 12V | ⬜ pendente |
| 3 | Termostato automático | Caixa fechada mantém 37,5 °C ± 0,5 °C por 2 h | ⬜ pendente |
| 4 | Controle de umidade | Temperatura E umidade nas faixas por 2 h | ⬜ pendente |
| 5 | Viragem automática | Bandeja vira sozinha no horário; para no "dia 18" | ⬜ pendente |
| 6 | Histórico e painel web | Painel no celular + reinício automático após queda de energia | ⬜ pendente |
| 7 | Segurança e alarmes | Teste de sabotagem: sensor desconectado dispara alarme; sobretemperatura corta aquecedor | ⬜ pendente |
| 8 | Ensaio geral | 72 h estáveis com a caixa vazia + manuais prontos | ⬜ pendente |

Legenda: ⬜ pendente · 🔄 em andamento · ✅ aprovado

## Compras

| Item | Fase | Status |
|---|---|---|
| Raspberry Pi Zero W (v1) | 0 | ✅ já tenho |
| Cartão microSD 32 GB + fonte do Pi | 0 | ⬜ |
| Header GPIO "hammer" (só se o Zero W estiver sem pinos) | 0 | ⬜ verificar |
| 2× sensor SHT31 ou BME280 (I2C) | 1 | ⬜ |
| Protoboard + jumpers | 1 | ⬜ |
| Módulo relé 4 canais 5V | 2 | ⬜ |
| Fonte 12V 10A + fusível/bornes | 2 | ⬜ |
| Aquecedor PTC 12V com ventoinha | 2 | ⬜ |
| Caixa de isopor ≥ 40 L | 3 | ⬜ |
| Ventoinha 12V 80 mm | 3 | ⬜ |
| Termo-higrômetro de referência | 3 | ⬜ |
| Módulo atomizador ultrassônico com driver + bandeja/esponja | 4 | ⬜ |
| Servo MG996R + step-down 12V→5V + tela plástica | 5 | ⬜ |
| Buzzer + LEDs + resistores | 7 | ⬜ |

## Decisões tomadas

- **2026-07-20** — Plano do projeto aprovado e mesclado na `main` (PR #1): 9 fases com checkpoints, aquecimento em 12V (segurança para leigo), OpenSCAD para peças 3D, WireViz para esquemas elétricos.
- **2026-07-20** — Revisão crítica do plano. Placa definida: **Pi Zero W (v1)**, que o Tiago já tem (não será comprado outro). Consequências registradas no PLANO.md: OS 32-bit obrigatório; servo com PWM via pigpio; Claude Code roda só no computador (via SSH ao Pi). Correções na lista de materiais: PTC limitado a **100 W** (150 W excede a fonte de 10 A); servo alimentado por **step-down 12V→5V**, nunca pelo 5V do Pi; relé precisa ser compatível com sinal **3,3 V** (low-level trigger); umidificador tem que ser **módulo atomizador com driver** que religa sozinho (mini umidificador USB de botão touch não serve para automação).

## Pendências e notas

- (vazio)

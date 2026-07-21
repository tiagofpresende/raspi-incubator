# Plano do Projeto — Incubadora de Ovos Automatizada com Raspberry Pi

Este documento é o plano completo do projeto, escrito para quem **não tem experiência em eletrônica nem programação**, mas conta com o auxílio do Claude em cada etapa. O projeto é dividido em **fases curtas e testáveis**: cada fase mistura um pouco de hardware e um pouco de software, termina com um **checkpoint de validação**, e você **só avança para a próxima fase quando a atual estiver funcionando**. Assim, se algo falhar, você sabe exatamente onde procurar.

---

## 1. Visão geral

**O que vamos construir:** uma caixa térmica onde um Raspberry Pi:

1. Mede temperatura e umidade continuamente;
2. Liga e desliga um aquecedor para manter ~37,5 °C;
3. Mantém a umidade na faixa correta;
4. Vira os ovos automaticamente a cada ~4 horas (até 3 dias antes da eclosão);
5. Mostra tudo num painel web acessível pelo celular e dispara alarme se algo sair do normal.

**Parâmetros de incubação (referência):**

| Parâmetro | Galinha | Codorna |
|---|---|---|
| Temperatura (ar forçado) | 37,5 °C | 37,5 °C |
| Umidade (fase inicial) | 50–55% | 45–55% |
| Umidade (últimos 3 dias) | 65–70% | 65–70% |
| Viragem | a cada 4 h, parar no dia 18 | a cada 4 h, parar no dia 15 |
| Eclosão | dia 21 | dia 17–18 |

Esses valores ficarão em um arquivo de configuração com "perfis" por espécie — nada será fixo no código.

**Arquitetura geral:**

```mermaid
flowchart LR
    subgraph Caixa da incubadora
        S1[Sensor temp/umidade 1] --> PI
        S2[Sensor temp/umidade 2] --> PI
        PI[Raspberry Pi] --> R[Módulo de relés]
        R --> AQ[Aquecedor PTC 12V]
        R --> UM[Umidificador]
        R --> VE[Ventoinha]
        PI --> SV[Servo de viragem]
        PI --> BZ[Buzzer de alarme]
    end
    PI --> WEB[Painel web no celular]
    PI --> LOG[(Histórico em SQLite)]
```

---

## 2. Ferramentas de desenho (peças 3D e esquemas de montagem)

Como você tem uma **Bambu Lab A1** e o Claude escreve código, usaremos ferramentas **baseadas em texto/código** — o Claude gera o arquivo, você só visualiza, ajusta medidas e imprime:

| Finalidade | Ferramenta | Como funciona |
|---|---|---|
| Peças 3D para imprimir | **OpenSCAD** (gratuito) | O Claude escreve um arquivo `.scad` (código paramétrico — ex.: "furo de 3 mm a 10 mm da borda"). Você abre no OpenSCAD, vê a peça em 3D, exporta `.stl` e fatia no **Bambu Studio**. Como é paramétrico, ajustar uma medida é mudar um número. |
| Esquema de ligações elétricas | **WireViz** (gratuito, Python) | O Claude escreve um arquivo `.yaml` descrevendo cada fio ("pino 2 do Pi → VCC do sensor, fio vermelho") e o WireViz gera um diagrama SVG bonito e legível, que vira parte do manual. |
| Fluxos e diagramas lógicos | **Mermaid** | Diagramas em texto dentro dos próprios arquivos Markdown (o GitHub renderiza sozinho, como o diagrama acima). |
| Manual de montagem | **Markdown** neste repositório | Passo a passo com fotos suas + diagramas do WireViz + imagens das peças. |

**Escolha de filamento:** a incubadora trabalha a ~37,5 °C com umidade alta — quente demais para PLA a longo prazo perto do aquecedor.
- **PETG**: todas as peças dentro da caixa (suportes de sensor, bandeja de viragem, dutos de ar, suporte do aquecedor) — aguenta calor e umidade.
- **PLA**: peças fora da caixa (caixa da eletrônica, suportes externos, painel de conectores).

---

## 3. Lista de compras

Compre por fase (a coluna "Fase" indica quando cada item é necessário) — assim você não gasta tudo de uma vez e pode ajustar o rumo. Preços em R$ são aproximados (Mercado Livre/AliExpress, 2026).

### Eletrônica principal

| Item | Qtd | Preço aprox. | Fase | Observação |
|---|---|---|---|---|
| Raspberry Pi Zero W (v1) — **já tem** | 1 | R$ 0 | 0 | Dá conta de tudo neste projeto (sensores, relés, painel Flask, SQLite). Exige **Raspberry Pi OS 32-bit Lite** (o chip ARMv6 não roda 64-bit). Se estiver sem pinos, usar **header "hammer" de encaixe (sem solda)** ou soldar |
| Header GPIO "hammer" (encaixe sem solda) — só se o Zero W estiver sem pinos | 1 | R$ 25–40 | 0 | Alternativa sem ferro de solda |
| Regulador step-down 12V→5V ≥3A (ou UBEC) | 1 | R$ 15–25 | 5 | Alimenta o servo a partir da fonte 12V (o 5V do Pi **não** aguenta o pico do servo — reinicia o Zero W). GND comum com o Pi |
| Cartão microSD 32 GB classe 10 | 1 | R$ 30–50 | 0 | Sistema operacional |
| Fonte oficial p/ o Pi (5V) | 1 | R$ 40–80 | 0 | Fonte ruim = travamentos misteriosos |
| Sensor de temperatura/umidade **SHT31 ou BME280** (módulo I2C) | 2 | R$ 25–50 cada | 1 | Dois sensores = redundância e segurança; são mais precisos e confiáveis que o DHT22 |
| Módulo relé **4 canais 5V com optoacoplador, acionamento por nível baixo (low-level trigger) compatível com sinal 3,3V** | 1 | R$ 25–40 | 2 | Liga/desliga aquecedor, umidificador e ventoinha. ⚠️ Critério de compra: muitos relés "5V" não chaveiam com o sinal de 3,3V do Pi — confirmar no anúncio "funciona com 3.3V/Raspberry Pi" |
| Fonte 12V 10A chaveada | 1 | R$ 50–80 | 2 | Alimenta aquecedor, ventoinhas e (via step-down) o servo |
| **Aquecedor PTC 12V com ventoinha (máx. 100 W)** | 1 | R$ 40–80 | 2 | ⚠️ Escolhido de propósito: funciona em 12V (baixa tensão, **seguro para leigos**) — evitamos mexer com 110/220V. ⚠️ **Não comprar acima de 100 W**: 150 W a 12 V puxa 12,5 A, mais que a fonte de 10 A aguenta; 100 W (~8,3 A) deixa folga e é mais que suficiente para uma caixa de isopor de 40 L |
| Ventoinha 12V 80 mm | 1–2 | R$ 15–25 cada | 3 | Circulação de ar (temperatura uniforme) |
| **Módulo atomizador ultrassônico com placa driver** (liga sozinho ao receber energia) | 1 | R$ 25–50 | 4 | ⚠️ **Não** comprar mini umidificador USB comum: a maioria tem botão touch e **não religa sozinha** quando o relé devolve a energia — inútil para automação. Plano A continua sendo bandeja de água + esponja (grátis) |
| Servo de alto torque **MG996R** | 1 | R$ 30–50 | 5 | Motor da viragem dos ovos. Alimentado pelo step-down 12V→5V, **nunca** pelo 5V do Pi |
| Buzzer ativo 5V + LEDs + resistores (kit) | 1 | R$ 15–25 | 7 | Alarme sonoro/visual |
| Jumpers fêmea-fêmea e macho-fêmea (kit 40 un.) | 1 | R$ 15–25 | 1 | Conexões sem solda |
| Protoboard 400 pontos | 1 | R$ 15–25 | 1 | Testes antes da montagem definitiva |
| Bornes/conector KRE + porta-fusível com fusível 10A (12V) | 1 kit | R$ 15–30 | 2 | Proteção do circuito 12V |

### Estrutura e apoio

| Item | Qtd | Preço aprox. | Fase | Observação |
|---|---|---|---|---|
| Caixa térmica de isopor grande (≥ 40 L) ou caixa de MDF | 1 | R$ 30–80 | 3 | O "corpo" da incubadora; isopor é o mais fácil de furar e isolar |
| Termo-higrômetro digital comum (independente) | 1 | R$ 20–40 | 3 | **Essencial**: valida a calibração dos nossos sensores |
| Bandeja rasa + esponja | 1 | R$ 10 | 4 | Reservatório de umidade |
| Tela/grade plástica | 1 | R$ 10–20 | 5 | Piso onde os ovos ficam |
| Filamento PETG | — | já tem | 3+ | Peças internas |
| Filamento PLA | — | já tem | 3+ | Peças externas |

**Total aproximado: R$ 400–750** (o Pi Zero W já está em mãos).

### Peças que serão impressas na Bambu A1 (projetadas em OpenSCAD ao longo das fases)

1. Suporte dos sensores (PETG) — fase 1
2. Caixa/painel da eletrônica com furos para cabos (PLA) — fase 2
3. Duto/defletor da ventoinha e suporte do aquecedor PTC (PETG) — fase 3
4. Suporte do umidificador/bandeja (PETG) — fase 4
5. **Bandeja basculante de ovos** + suporte do servo + braço de acionamento (PETG) — fase 5, a peça mais elaborada do projeto
6. Painel externo para LEDs/buzzer (PLA) — fase 7

---

## 4. Fases do projeto

Regra de ouro: **cada fase termina num checkpoint. Só siga adiante quando o checkpoint passar.** Em toda fase de software existe um "modo simulação" — o programa roda no seu computador ou no Pi *sem* o hardware real, usando sensores falsos, para testar a lógica antes de ligar qualquer fio.

---

### Fase 0 — Preparar o Raspberry Pi (só software + 1 LED)

**Compras:** microSD, fonte, kit de LEDs/jumpers (+ header hammer se o Zero W estiver sem pinos). O Pi Zero W já está em mãos.

**Passos:**
1. Gravar o **Raspberry Pi OS Lite 32-bit** no cartão SD (programa oficial "Raspberry Pi Imager", com Wi-Fi e SSH já configurados na gravação) — no Zero W (v1) tem que ser a versão 32-bit;
2. Ligar o Pi e acessá-lo pelo seu computador via SSH (o Claude te guia comando a comando);
3. Criar o esqueleto do projeto em Python neste repositório;
4. Ligar um LED a um pino GPIO e fazer o software piscá-lo.

**✅ Checkpoint 0:** você consegue entrar no Pi pelo computador e um comando seu faz o LED piscar. *Isso prova que o "cérebro" funciona e que software controla hardware.*

---

### Fase 1 — Ler temperatura e umidade

**Compras:** 2× sensor SHT31/BME280, protoboard, jumpers.

**Passos:**
1. *Software primeiro (simulação):* programa de leitura com um "sensor falso" que inventa valores — a estrutura do código nasce e é testada sem hardware;
2. *Hardware:* conectar os 2 sensores reais ao Pi (4 fios cada, sem solda — diagrama WireViz gerado pelo Claude);
3. Trocar o sensor falso pelo driver real e imprimir as leituras na tela a cada 5 segundos;
4. Comparar com o termo-higrômetro independente e aplicar correção de calibração na configuração.

**✅ Checkpoint 1:** as leituras dos 2 sensores aparecem a cada 5 s, batem entre si (±0,5 °C) e batem com o termômetro de referência. *Os "olhos" da incubadora funcionam.*

---

### Fase 2 — Ligar e desligar o aquecedor

**Compras:** módulo relé, fonte 12V, aquecedor PTC 12V, bornes + fusível.

**Passos:**
1. *Hardware:* montar o circuito 12V — fonte → fusível → relé → aquecedor PTC (tudo em baixa tensão; diagrama WireViz passo a passo);
2. *Software:* comando manual `aquecedor liga/desliga` no terminal;
3. Imprimir a caixa da eletrônica (PLA) para organizar Pi + relés + fonte fora da zona quente.

**✅ Checkpoint 2:** um comando digitado liga o aquecedor (ar quente saindo) e outro desliga. *As "mãos" da incubadora funcionam.*

> ⚠️ **Segurança:** todo o projeto foi desenhado para você **nunca precisar mexer em fios de 110/220V** — a única coisa ligada na tomada são fontes prontas e seladas (a do Pi e a de 12V). Mesmo assim: circuito 12V sempre com fusível, e nada de deixar fios desencapados.

---

### Fase 3 — Termostato: manter a temperatura sozinho

**Compras:** caixa de isopor, ventoinha 12V, termo-higrômetro de referência. **Impressões:** suporte do aquecedor, duto da ventoinha, suporte dos sensores (PETG).

**Passos:**
1. *Software primeiro (simulação):* o controle "liga o aquecedor abaixo de 37,3 °C, desliga acima de 37,7 °C" (histerese) é testado com uma **caixa virtual** — um modelo simples que simula o ar esquentando e esfriando. A lógica é aprovada no computador antes de qualquer teste real;
2. *Hardware:* montar aquecedor, ventoinha e sensores dentro da caixa de isopor nas peças impressas;
3. Rodar o controle real e ajustar os limites observando o comportamento.

**✅ Checkpoint 3:** a caixa **fechada e vazia** mantém 37,5 °C ± 0,5 °C por **pelo menos 2 horas** sem intervenção, confirmado pelo termômetro independente. *O coração do projeto está batendo.*

---

### Fase 4 — Controlar a umidade

**Compras:** bandeja + esponja, mini umidificador USB. **Impressões:** suporte do umidificador (PETG).

**Passos:**
1. Medir a umidade "natural" da caixa só com a bandeja de água (às vezes já basta!);
2. Se precisar de mais: umidificador acionado por um canal do relé, com a mesma lógica de histerese da temperatura (reaproveitando o código da fase 3);
3. Adicionar à configuração os dois regimes: incubação (50–55%) e eclosão (65–70%).

**✅ Checkpoint 4:** caixa fechada mantém temperatura **e** umidade nas faixas alvo por 2+ horas. 

---

### Fase 5 — Viragem automática dos ovos

**Compras:** servo MG996R, step-down 12V→5V (ou UBEC), tela plástica. **Impressões (PETG):** bandeja basculante, suporte do servo, braço de acionamento — o conjunto mecânico mais elaborado; o Claude projeta em OpenSCAD parametrizado pelo tamanho da sua caixa e dos ovos.

> ⚠️ **Alimentação do servo:** o MG996R puxa picos de corrente que o 5V do Pi não fornece — ligado direto, ele **reinicia o Zero W**. Ele será alimentado pela fonte 12V através do step-down 5V, com o GND em comum com o Pi (só o fio de sinal vai ao GPIO). E o sinal PWM será gerado com **pigpio** (PWM por hardware/DMA) — o PWM por software comum faz o servo tremer no Zero W.

**Passos:**
1. *Bancada primeiro:* montar e testar o mecanismo **fora da caixa** — o servo inclina a bandeja ~45° para cada lado, suavemente;
2. *Software:* comando de viragem manual; depois o agendador (a cada 4 h) e o **calendário de incubação** — a partir do dia configurado (18 para galinha), a viragem para sozinha;
3. Instalar o conjunto dentro da caixa; testar com ovos de verdade *não fecundados* (peso real).

**✅ Checkpoint 5:** a bandeja vira sozinha no horário programado, suavemente, sem travar, e o log registra cada viragem. Simular "dia 18" na configuração e confirmar que a viragem para.

---

### Fase 6 — Histórico e painel web

**Compras:** nenhuma. **Software:**
1. Gravar todas as leituras e eventos (liga/desliga, viragens) em um banco SQLite no próprio Pi;
2. Painel web (Flask) na rede local: temperatura e umidade atuais, gráfico das últimas 24 h, dia do ciclo de incubação, contagem regressiva para eclosão e botões de override manual (ex.: "virar agora");
3. Deixar tudo iniciando sozinho quando o Pi liga (serviço systemd).

**✅ Checkpoint 6:** você abre o painel **no celular**, vê os gráficos e aciona uma viragem manual; desligar e religar o Pi da tomada e tudo volta sozinho, sem teclado nem tela.

---

### Fase 7 — Segurança e alarmes

**Compras:** buzzer + LEDs. **Impressões:** painel externo (PLA).

**Software/hardware:**
1. **Corte de segurança:** temperatura acima de 38,5 °C → desliga o aquecedor imediatamente, independentemente do resto do programa;
2. **Falha de sensor:** leituras ausentes ou os 2 sensores discordando muito → alarme e modo seguro;
3. Buzzer + LED vermelho para alarmes; notificação também no painel web;
4. Watchdog: se o programa travar, o sistema o reinicia sozinho.

**✅ Checkpoint 7 (teste de sabotagem):** desconectar um sensor de propósito → alarme dispara e o sistema entra em modo seguro; simular sobretemperatura na configuração → aquecedor corta. *Confiamos vidas (de pintinhos) a este sistema — ele precisa falhar bem.*

---

### Fase 8 — Ensaio geral e manual de operação

1. **Rodar a incubadora vazia por 72 h seguidas** — temperatura e umidade estáveis, viragens no horário, zero travamentos (o painel web comprova com os gráficos);
2. Escrever o **manual de operação** (`docs/manual.md`): como carregar os ovos, o que verificar diariamente, o que fazer em cada alarme, limpeza entre ciclos;
3. Consolidar o **manual de montagem** com os diagramas WireViz e fotos da sua montagem.

**✅ Checkpoint final:** 72 h estáveis + manuais prontos → **a incubadora está aprovada para receber ovos fecundados.** 🐣

---

## 5. Estrutura do repositório (será criada ao longo das fases)

```
raspi-incubator/
├── PLANO.md                  # este documento
├── README.md
├── config.yaml               # pinos, calibração, perfis por espécie
├── incubator/                # código Python
│   ├── sensors.py            # sensores reais + simulados
│   ├── actuators.py          # relés, servo, buzzer
│   ├── controller.py         # termostato, umidade, agendador de viragem
│   ├── safety.py             # cortes e alarmes
│   ├── datalog.py            # histórico SQLite
│   └── main.py
├── web/                      # painel Flask
├── hardware/
│   ├── scad/                 # peças 3D em OpenSCAD (→ STL → Bambu Studio)
│   ├── stl/                  # STLs exportados prontos para fatiar
│   └── wiring/               # esquemas WireViz (.yaml → .svg)
├── docs/
│   ├── montagem.md           # manual de montagem ilustrado
│   └── manual.md             # manual de operação
├── systemd/                  # inicialização automática
└── tests/                    # testes automáticos (rodam em modo simulação)
```

## 6. Como trabalharemos juntos

Em cada fase, o fluxo com o Claude é sempre o mesmo:

1. **Claude gera** o código, as peças `.scad` e o diagrama de ligação da fase;
2. **Você executa** os passos físicos (conectar fios conforme o diagrama, imprimir peças, montar) — sempre com o passo a passo por escrito;
3. **Rodamos o checkpoint juntos** — se falhar, o Claude ajuda a diagnosticar antes de seguir;
4. Só então passamos à fase seguinte.

**Próximo passo sugerido:** aprovar este plano, fazer as compras da **Fase 0** (Pi + cartão + fonte, se ainda não tiver) e começar a preparação do Raspberry Pi.

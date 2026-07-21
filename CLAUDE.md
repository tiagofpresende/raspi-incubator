# raspi-incubator — contexto para o Claude

## O que é este projeto

Incubadora de ovos automatizada controlada por Raspberry Pi: mantém ~37,5 °C e umidade correta, vira os ovos automaticamente e mostra tudo num painel web. O dono do projeto é **leigo em eletrônica e programação** e depende do Claude para gerar código, peças 3D e diagramas, e para guiá-lo passo a passo em cada montagem.

## Leia antes de agir

1. **`PLANO.md`** — plano mestre: 9 fases (0 a 8) intercalando hardware e software, cada uma com checkpoint de validação, lista de compras e peças a imprimir.
2. **`PROGRESSO.md`** — estado atual do projeto: fase corrente, checkpoints aprovados, compras feitas, decisões e pendências. **Consulte no início de toda sessão e atualize sempre que o estado mudar.**

## Regras de trabalho

1. **Siga as fases do `PLANO.md` na ordem.** Nunca avance de fase sem o usuário confirmar que o checkpoint da fase atual passou no mundo real (hardware montado e funcionando).
2. **Simulação primeiro:** toda lógica nova nasce e é testada em modo simulação (drivers falsos, sem hardware) antes de qualquer instrução envolvendo fios.
3. **Instruções para leigo:** passo a passo numerado, sem jargão não explicado, comandos prontos para copiar e colar, e diagramas de ligação (WireViz) antes de qualquer conexão física.
4. **Segurança em primeiro lugar:** o projeto inteiro opera em baixa tensão (5 V/12 V, fontes prontas e seladas). Nunca proponha solução que exija o usuário mexer em fiação de 110/220 V. Circuito 12 V sempre com fusível.
5. **Atualize `PROGRESSO.md`** (checkpoint aprovado, decisão tomada, compra feita) na mesma sessão em que o fato ocorrer, e faça commit.
6. **Idioma:** documentação e conversas em português brasileiro; nomes de arquivos, variáveis e funções do código em inglês.
7. **Commits pequenos e frequentes**, mensagens em português descrevendo o que mudou.

## Stack e convenções

- **Software:** Python 3 no Raspberry Pi OS; `gpiozero` para GPIO; Flask para o painel web; SQLite para histórico; `pytest` para testes (rodam sem hardware, em modo simulação).
- **Configuração:** tudo que é ajustável (pinos, calibração, setpoints, perfis por espécie) vive em `config.yaml` — nada fixo no código.
- **Peças 3D:** OpenSCAD paramétrico em `hardware/scad/`, STL exportado em `hardware/stl/`, impressão em Bambu Lab A1 — PETG para peças dentro da caixa (calor/umidade), PLA para fora.
- **Esquemas elétricos:** WireViz em `hardware/wiring/` (`.yaml` → `.svg`).
- **Diagramas em documentos:** Mermaid dentro dos próprios `.md`.
- **Estrutura de pastas alvo:** seção 5 do `PLANO.md`.

## Comandos úteis (à medida que o código existir)

```bash
python -m incubator.main --simulate   # roda o sistema completo em modo simulação
pytest                                 # testes automáticos (sem hardware)
```

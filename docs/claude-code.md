# Como tocar este projeto com o Claude Code CLI

Guia para trabalhar no projeto usando o Claude Code no terminal do seu computador (e, mais tarde, direto no Raspberry Pi).

## 1. Instalar o Claude Code

No seu computador (Windows, Mac ou Linux):

```bash
npm install -g @anthropic-ai/claude-code
```

(Precisa do Node.js instalado — https://nodejs.org. Alternativas de instalação: https://code.claude.com/docs)

Depois, na primeira vez, faça login:

```bash
claude
# ele abre o navegador para você entrar com sua conta Claude
```

## 2. Clonar o repositório e iniciar

```bash
git clone https://github.com/tiagofpresende/raspi-incubator.git
cd raspi-incubator
claude
```

**Importante:** sempre inicie o `claude` **dentro da pasta do projeto**. Ele lê automaticamente o `CLAUDE.md`, que contém as regras do projeto (seguir as fases, modo simulação primeiro, instruções para leigo, segurança em 12V etc.) — você não precisa explicar o contexto toda vez.

## 3. Fluxo de trabalho por fase

O projeto avança pelas fases do [`PLANO.md`](../PLANO.md), e o estado fica registrado no [`PROGRESSO.md`](../PROGRESSO.md). O ciclo em cada fase é:

1. Abra o `claude` na pasta do projeto e diga onde você está. Exemplos de prompts:
   - `Vamos começar a fase 0. Já tenho o Raspberry Pi Zero W e comprei o cartão SD. Me guie passo a passo.`
   - `Continuando a fase 1: os sensores chegaram. Gere o diagrama de ligação e me explique como conectar.`
   - `Rodei o teste e deu este erro: (cole o erro). O que faço?`
2. O Claude gera o código/peças/diagramas da fase, te dá o passo a passo físico e roda os testes em modo simulação.
3. Vocês executam o **checkpoint** da fase juntos. Só diga "checkpoint aprovado" quando funcionar de verdade.
4. Peça: `Checkpoint da fase X aprovado. Atualize o PROGRESSO.md, faça commit e me diga as compras da próxima fase.`

## 4. Dicas práticas

- **Uma fase por vez.** Se a conversa ficou longa ou você mudou de assunto, use `/clear` para começar limpa — o `CLAUDE.md` e o `PROGRESSO.md` recolocam o Claude no contexto.
- **Cole erros inteiros.** Mensagem de erro completa ajuda muito mais que "não funcionou".
- **Fotos ajudam:** você pode arrastar uma foto da montagem para o terminal do Claude Code e perguntar "está certo assim?".
- **Commits:** peça ao Claude para commitar e dar push ao final de cada sessão produtiva — o repositório é o backup do projeto.
- **Peças 3D:** o Claude gera os arquivos `.scad`; você abre no OpenSCAD (gratuito, https://openscad.org), exporta `.stl` e fatia no Bambu Studio.
- **Esquemas elétricos:** o Claude gera `.yaml` do WireViz e o comando para converter em imagem (`wireviz arquivo.yaml`).

## 5. Rodando no Raspberry Pi (a partir da fase 0)

Quando o Pi estiver funcionando, o fluxo é um só: **Claude Code roda no seu computador** e você acessa o Pi por SSH — o Claude te dá os comandos para colar no terminal do Pi.

> Nota: não dá para instalar o Claude Code no próprio Pi Zero W — o chip dele (ARMv6, 512 MB de RAM) não roda o Node.js necessário. Isso não faz falta: o Pi só executa o código; quem pensa é o Claude no seu computador.

O deploy do código no Pi será sempre `git pull` dentro do Pi — outra razão para manter tudo commitado.

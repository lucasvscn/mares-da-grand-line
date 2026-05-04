# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

**RPG Marés da Grand Line** — um manual de RPG de mesa
ambientado no universo de One Piece. Não é software. Não há
build, lint, testes ou toolchain. Os artefatos são documentos
Markdown destinados a serem lidos, impressos e jogados.

## Arquivos

- `rpg-mares-da-grand-line.md` — manual de regras (fonte única
  de verdade do sistema). Tudo deriva daqui.
- `ficha-personagem.md` — ficha de uma página. Toda alteração
  de regra com impacto na ficha precisa ser refletida aqui.
- `guia-de-historias.md` — método para criar aventuras
  one-shot de 40 a 60 minutos para 2 a 4 jogadores. Inclui
  template preenchível, lista de verificação e contrato de
  geração para agentes de IA. Não é fonte de regra: se houver
  conflito com o manual, o manual vence.

## Público e restrições de design

- **Público-alvo:** adolescentes a partir de 12 anos, sem
  experiência prévia com RPG.
- **Meta de onboarding:** as regras devem caber em uma
  explicação de 5 minutos ou menos. Existe um bloco final no
  manual ("Explicação para novos jogadores em 5 minutos") que
  resume o sistema inteiro — se alguma alteração quebrar esse
  resumo, a alteração está errada, não o resumo.
- **Tom:** carregar as características clássicas de RPG
  (atributos, rolagem de dados, dano, evolução, mestre,
  tripulação) sem complexidade desnecessária.
- **Idioma:** português brasileiro, linguagem simples e direta.

## Princípios do sistema (não quebrar sem motivo forte)

- **Resolução única:** 2d6 + atributo. 10+ pleno · 7–9 com
  custo · 6− falha com reviravolta. Toda mecânica nova deve
  caber nessa rolagem; não introduzir tabelas paralelas, dados
  diferentes, ou subsistemas.
- **Três atributos apenas:** Punho, Astúcia, Espírito.
  Distribuição fixa +2 / +1 / 0. Não adicionar um quarto.
- **Vigor 3 (4 para humano comum):** dano é sempre −1. Não
  introduzir tipos de dano, armaduras ou resistências.
- **Uma escolha de poder:** Fruto do Diabo, Haki, ou Humano
  Comum. Não combinar.
- **Caminhos dão +1 ou um truque por cena**, nunca mais. Se
  um Caminho novo precisar de mais que isso, ele está
  invadindo terreno de evolução por marco.
- **Evolução por marco narrativo**, não por XP contado. O
  Mestre dos Mares decide quando.
- **Sem morte automática.** Em 0 Vigor o personagem fica Fora
  de Combate; só morre se a história pedir e o jogador
  concordar.

## Convenções de escrita

- Quebra de linha em ~72 colunas no Markdown.
- Emojis permitidos com parcimônia: apenas em quadros
  indicativos, ícones de seção ou destaques pontuais (ex.:
  ⚔️ combate, ⚓ navegação, 💀 perigo). Nunca no corpo do
  texto corrido nem em respostas conversacionais.
- Sem afirmações vazias ("ótimo!", "perfeito!"), sem resumos
  finais redundantes, sem hedging ("talvez", "pode ser que").
- Líder da seção primeiro: regra ou fato, depois exceções e
  exemplos.
- Termos do sistema em **negrito** na primeira menção de cada
  seção (Vigor, Sonho, Caminho, Haki, Mestre dos Mares).
- O mestre é sempre **Mestre dos Mares** — nunca "GM",
  "narrador" sozinho, ou "Capitão da Mesa" (nome antigo,
  removido).

## Quando alterar regras

1. Alterar primeiro `rpg-mares-da-grand-line.md`.
2. Conferir se o bloco "Explicação para novos jogadores em
   5 minutos" continua verdadeiro. Se não, a regra está
   complexa demais ou o resumo precisa ser reescrito junto.
3. Propagar para `ficha-personagem.md` qualquer mudança que
   afete: atributos, valores de Vigor, lista de Caminhos,
   opções de poder, marcos, ou itens iniciais.
4. Propagar para `guia-de-historias.md` qualquer mudança que
   afete calibragem de combate (Vigor de mooks/vilão), número
   de jogadores suportados, duração de sessão, ou restrições
   de tom e conteúdo.

## Quando gerar aventuras

Sempre seguir `guia-de-historias.md`. As regras-chave para
agentes:

- Pedir Sonhos e Caminhos antes de gerar. Sem isso, parar.
- Entregar a aventura no formato do **Modelo preenchível**,
  sem omitir slots e sem inventar slots novos.
- Auto-validar contra a **Lista de verificação final**
  antes de responder. Se algum item falhar, refazer — não
  entregar parcial.

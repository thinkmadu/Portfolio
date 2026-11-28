# Perfil visual

Este documento junta tudo o que a Madu escolheu nas demos, rodada por rodada, em 28/11/2026. A versão de referência é a **versão 5** das [demos](https://claude.ai/artifact/DUZDEpAaCmJGtydp8f1VZG), que ela marcou como favorita.

Aqui só entra o que ela disse ou escolheu. Os códigos D entre parênteses apontam para [preferences.md](preferences.md). O que ainda é hipótese fica separado no fim.

## 1. Ideia em uma frase

É um caderno de trabalho escuro. A tipografia é serifada e grande, a arte é gerada por regra (halftone e pixel) e o terminal aparece só como camada: atalhos, console e easter eggs.

## 2. Estrutura da página

| Parte    | Como fica                                                                                                               | Origem        |
| -------- | ----------------------------------------------------------------------------------------------------------------------- | ------------- |
| Barra    | Pato em pixel e nome à esquerda. Atalhos à direita, no formato "[p] projetos"                                           | D13, D17, D24 |
| Abertura | Ocupa a tela: só a frase e a constelação, com céu de estrelas. Embaixo fica "role para ver os projetos"                 | D29           |
| Projetos | Cards em grade (3 colunas no computador, lista no celular). Ao rolar, os cards sobem em sequência e a figura se desenha | D09, D15, D29 |
| Pesquisa | Bloco de texto com rótulo e um pato com lupa                                                                            | D21           |
| Sobre    | Bloco de texto com rótulo e um pato com coração                                                                         | D21           |
| Rodapé   | Contatos sem sublinhado e "quack? tente ~"                                                                              | D13, D14, D33 |
| Console  | Abre com `~`. Comandos: ajuda, projetos, sobre, contato, quack, limpar, sair                                            | D14           |

## 3. Cor

O fundo é preto com acentos azul e roxo (D09). Valores usados nas demos:

| Papel          | Valor   |
| -------------- | ------- |
| Fundo          | #0b0b10 |
| Superfície     | #13131b |
| Texto          | #ecebf3 |
| Texto de apoio | #8f8ea0 |
| Azul           | #6d8bff |
| Roxo           | #b08cff |
| Linha          | #25243a |

A cor do halftone ainda vai ser escolhida (D36). As opções suaves são lavanda (#9d8fc9 e #c7bdea), azul (#7d8fc4 e #b3c0ee) e névoa (#8c8aa0 e #c4c2d4).

## 4. Tipografia

| Uso                        | Fonte                                                                                       | Origem |
| -------------------------- | ------------------------------------------------------------------------------------------- | ------ |
| Nome e frase de abertura   | Instrument Serif                                                                            | D23    |
| Destaque na frase          | Instrument Serif itálico, em roxo                                                           | D11    |
| Atalhos, rótulos, legendas | JetBrains Mono                                                                              | D13    |
| Texto corrido              | Atkinson Hyperlegible (só nas demos; a fonte do corpo ainda está pendente no Design System) | n/d    |

## 5. Arte

- **Cards de projeto:** halftone em pontos (D34, D36). Cada card mostra uma figura gerada por regra (rosa, lissajous, anéis, espiral, grade). A figura muda com a posição do mouse e se mexe devagar.
- **Patos:** sempre em pixel art, desenhados pelo método de [kirupa/pixelperfect](https://github.com/kirupa/pixelperfect) (D32, D35). Há três: o pato do card escondido (Fig. 0), o pato com lupa e o pato com coração. As grades estão em [patos.md](patos.md).
- **Pato da barra:** é o pixel pequeno, que ela pediu para manter (D24).

## 6. Atalhos

Cada atalho vem escrito ao lado do rótulo, como "[p] projetos". O "[p]" fica numa caixa azul escura com texto azul claro (print dela, D28). Não há sublinhado (D17), e o link não ganha fundo: no passar do mouse, só a caixa fica mais clara.

## 7. Movimento

| Elemento        | Movimento                                                                                                      | Origem   |
| --------------- | -------------------------------------------------------------------------------------------------------------- | -------- |
| Céu da abertura | Caracteres que piscam devagar                                                                                  | D18      |
| Céu da página   | O mesmo céu, bem mais apagado, atrás da página toda                                                            | D30      |
| Constelação     | Luz suave atrás, linhas pontilhadas que fluem e uma lua em órbita. "(ajustes)" e o ponto central ficam parados | D18, D26 |
| Cards           | Sobem em sequência ao entrar na tela. A figura se desenha e depois se mexe devagar                             | D29      |
| Fig. 0          | No hover, o pato em pixel aparece boiando                                                                      | D20      |

Com movimento reduzido ligado no sistema, tudo fica parado. Os alvos clicáveis nunca se movem sozinhos.

## 8. O que ela não quer

Os itens a seguir estão em [anti-patterns.md](anti-patterns.md):

- terminal como estrutura da página (A08);
- pato em traço de contorno (A07);
- sublinhado nos atalhos e nos contatos (A10, A13);
- ASCII pesado (A11);
- rótulo central piscando (A12).

## 9. Ainda em aberto

- **Cor do halftone:** lavanda suave, azul suave, névoa ou a de antes.
- **Hipóteses:** H02 (terminal como camada), H04 (detalhe na arte, interface limpa), H05 (preto com acento frio) e I04 (atalho escrito ao lado do rótulo) estão confirmadas pelas escolhas, mas só viram **validadas** com um "pode" dela.
- **Desempenho:** antes de levar para o site, conferir halftone animado em canvas, céu em texto e constelação contra os orçamentos de `docs/seguranca-e-desempenho.md`.

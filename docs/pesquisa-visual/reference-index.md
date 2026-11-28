# Índice de referências

Catálogo das referências visuais que a Madu enviou. Cada entrada separa o que foi **observado**, o que é **interpretação** e o que ainda **falta conferir**. Nada aqui é preferência consolidada: as preferências ficam em [preferences.md](preferences.md), com status próprio.

Primeira leva: 28/11/2026, 12 referências (3 do Godly, 9 do Siteinspire).

## Como ler a evidência

| Código | Fonte                                                                     | Força                                                       |
| ------ | ------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **M**  | Comentário da própria Madu sobre a referência                             | A mais forte, mas vale para aquela referência               |
| **T**  | Texto, estrutura e nomes de arquivo lidos na página                       | Fato, mas sem aparência (cor, tamanho, peso)                |
| **G**  | Categorias e créditos da galeria (Godly, Siteinspire) ou do autor         | Rótulo de terceiros: confiável para tipo, vago para detalhe |
| **I**  | Interpretação minha a partir de T e G                                     | Precisa de validação                                        |
| **V?** | Só dá para confirmar olhando a página renderizada (passada visual futura) | Lacuna                                                      |

Limite desta leva: a análise foi feita sem navegador (nem a extensão do Chrome nem o navegador do app estavam conectados). Li o conteúdo das páginas, os metadados e as descrições dos autores, mas não o CSS. Por isso **cor exata, tamanho de corpo, peso de traço, espaçamento e movimento estão marcados V?** em quase todas as entradas. A passada visual entra como segunda leva, sem refazer esta.

## Resumo

| ID  | Referência                                                  | Origem      | O que a Madu disse                                                            | Categorias principais (G)                         | Padrões (ver abaixo)       |
| --- | ----------------------------------------------------------- | ----------- | ----------------------------------------------------------------------------- | ------------------------------------------------- | -------------------------- |
| R01 | [Noa Wynn (template)](https://godly.design/templates/noa/)  | Godly       | "organização visual limpa, sem detalhes extremamente elaborados e chamativos" | Portfolio, Big Type, Minimal, Typographic         | P1, P4, P5, P9             |
| R02 | [Xirex (template)](https://godly.design/templates/xirex/)   | Godly       | "gostei das artes/ícones"                                                     | SaaS, Dark, Animated, Parallax, Big Type (rodapé) | P6, P7, P8                 |
| R03 | [Soren (template)](https://godly.design/templates/soren/)   | Godly       | "gostei das artes/ícones"                                                     | Portfolio, Black & White, Big Type, Animation     | P1, P2, P3, P4, P7, P8, P9 |
| R04 | [Type Darkroom](https://typedarkroom.com/)                  | Siteinspire | "me agradam visualmente"                                                      | Big Type, Typographic, Type Foundry               | P1, P2, P4, P7, P10        |
| R05 | [Under10Archive](https://under10archive.com/)               | Siteinspire | idem                                                                          | Black & White, Typographic, Music, History        | P1, P3, P5, P10            |
| R06 | [Il Capo Production](https://ilcapoproduction.com/)         | Siteinspire | idem                                                                          | Big Type, Typographic, Animation & Moving Image   | P1, P3, P4, P8             |
| R07 | [DVTK](https://dvtk.us/)                                    | Siteinspire | idem                                                                          | Typographic, Unusual Layout, Technology           | P1, P3, P10                |
| R08 | [Openfield](https://of.domains/)                            | Siteinspire | idem                                                                          | Typographic                                       | P1, P2, P7                 |
| R09 | [stripe.dev](https://stripe.dev/)                           | Siteinspire | idem                                                                          | Monochrome, Typographic, Web & App Development    | P1, P2, P3, P5, P6, P7     |
| R10 | [Schemas of Uncertainty](https://schemasofuncertainty.com/) | Siteinspire | idem                                                                          | Typographic                                       | P1, P10                    |
| R11 | [Geckeler Michels](https://www.geckelermichels.com/)        | Siteinspire | idem                                                                          | Typographic, Portfolio, Furniture                 | P1, P3, P9                 |
| R12 | [Maximilian Kaspar](https://www.maximiliankaspar.com/)      | Siteinspire | idem                                                                          | Big Type, Minimal, Portfolio, Personal            | P1, P2                     |

## Padrões recorrentes

Contagem sobre as 12 referências. Um padrão só vira hipótese de preferência quando aparece em 3 ou mais referências **e** em pelo menos uma das três que ela comentou (R01 a R03).

| ID  | Padrão                                                                                          | Onde aparece                                        | Contagem | Força      |
| --- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------- | -------- | ---------- |
| P1  | Tipografia como protagonista (a letra é a imagem principal)                                     | R01, R03 a R12                                      | 11 de 12 | alta (G)   |
| P2  | Monoespaçada ou ASCII como **camada** (rótulo, menu, figura), não como página inteira           | R03, R04, R08, R09, R12 (V?)                        | 5 de 12  | média      |
| P3  | Conteúdo em índice ou lista com metadado (nome, tipo, ano, contagem)                            | R03, R05, R06, R07, R09, R11                        | 6 de 12  | alta (T)   |
| P4  | Navegação curta: 2 a 3 itens com rótulo literal                                                 | R01, R03, R04, R06                                  | 4 de 12  | média (T)  |
| P5  | Interface neutra (preto, branco, cinza); cor saturada só no conteúdo                            | R01, R03, R05, R09                                  | 4 de 12  | média      |
| P6  | Rótulos sistemáticos: barra, número, contagem entre parênteses                                  | R02, R04, R09 (e o site atual)                      | 3 de 12  | média (T)  |
| P7  | Arte gerada ou geométrica (ASCII, figura paramétrica, traço e ícone), não ilustração figurativa | R02, R03, R04, R08, R09                             | 5 de 12  | média      |
| P8  | Movimento no texto e no passar do mouse, não em cena contínua                                   | R01, R03, R06 (R02 é o contraexemplo, com parallax) | 3 de 12  | baixa (V?) |
| P9  | Texto curto, primeira pessoa, com status de disponibilidade no topo                             | R01, R03, R11                                       | 3 de 12  | média (T)  |
| P10 | Enquadramento de arquivo ou pesquisa (o site é um acervo, não uma vitrine)                      | R04, R05, R07, R10                                  | 4 de 12  | média      |

Contraexemplo importante: **R02 (Xirex)** é uma página de venda com 7 itens de menu e 16 seções, escura, com parallax e contadores animados. Ela é o oposto de P4 e P8. A Madu disse que gostou das **artes e ícones** dele, não do site inteiro. Tratar R02 como fonte de componente (ornamento e ícone), não de estrutura.

## Fichas

### R01 Noa Wynn (template Framer)

- **Links:** [Godly](https://godly.design/templates/noa/), [demo](https://wynn-template.framer.website/). Autor: Bryn Taylor.
- **M:** gostou da organização visual limpa, sem detalhes extremamente elaborados e chamativos.
- **G:** Portfolio, Big Type, Big Type in Footer, Minimal, Colorful, Typographic, Personal. Subtítulo do autor: "Clean Minimal Designer Portfolio".
- **T:** 3 itens de menu (About, Work, Contact). Home com 5 seções, nesta ordem: abertura com nome e "Open to new projects", habilidades (5 itens), clientes (5 nomes), trabalhos (5 cartões), contato. Cada cartão de trabalho tem a imagem do projeto sobre fundo de cor própria (texto alternativo cita "soft violet background", vermelho, amarelo, escuro). Autor cita animação de carregamento e transformações 3D.
- **I:** "limpo" aqui é **pouca coisa por tela e uma função por seção**: 3 rotas, 5 blocos, cada bloco com um único tipo de conteúdo. A cor mora nos cartões de projeto, não na interface. É a referência mais próxima do que ela chama de limpo.
- **V?:** fontes, tamanhos, espaçamento entre seções, intensidade da animação de entrada.

### R02 Xirex (template Framer)

- **Links:** [Godly](https://godly.design/templates/xirex/), [demo](https://xirex.framer.ai/). Autor: N!nh Studio.
- **M:** gostou das artes e ícones.
- **G:** SaaS, AI, Dark, Animated, Parallax, Cards, Big Footer.
- **T:** ornamentos de **linha e traço** em SVG de 150 x 151 px (texto alternativo "Line decoration", "Dash decoration"); ícones de tecnologia em SVG de 32 x 32 px; logos de cliente em SVG de 83 x 24 px; gráficos em PNG; um vídeo WEBM. Rótulos ".01" a ".03" e chamadas em barra ("/ SIMPLE. / PRACTICAL. / EFFECTIVE."). 7 itens de menu, 16 seções.
- **I:** o que ela chamou de "artes" provavelmente é o **sistema de ornamento em traço** (poucas formas geométricas repetidas) e o **conjunto de ícones de tamanho único**. Isso é arte com regra, não ilustração solta. A estrutura da página não entra.
- **V?:** espessura do traço (ela criticou "traços muito finos" no figcraft, então isso precisa ser visto), cor dos ícones, se as linhas animam.

### R03 Soren (template Framer)

- **Links:** [Godly](https://godly.design/templates/soren/), [página do autor](https://www.bryntaylor.co.uk/resources/soren-framer-template), [demo](https://soren-template.framer.website/). Autor: Bryn Taylor.
- **M:** gostou das artes e ícones.
- **G:** Portfolio, Black & White, Big Type, Animation.
- **T:** o autor descreve "an animated ASCII hero", passagem de mouse com rolagem de texto ("text-roll link hovers"), nome gigante em serifa e uma camada de interface em monoespaçada. Fontes declaradas pelo autor, todas abertas: **Halibut** (serifa de título), **Switzer** (texto), **Chivo Mono** (interface). Menu com 3 itens (Work, About, Contact), relógio e sigla de cidade no topo. 7 seções: abertura, índice de trabalhos, sobre, processo, depoimentos, experiência, contato.
- **I:** é a prova de que **a estética de terminal pode sobreviver como camada**: ASCII só na abertura, mono só nos rótulos, e o resto em fontes proporcionais. Três famílias, cada uma com um papel fixo. É a referência mais próxima do portfólio atual e a mais útil para decidir o que fica.
- **V?:** contraste do preto e branco, densidade do ASCII, duração da animação.

### R04 Type Darkroom

- **Link:** [typedarkroom.com](https://typedarkroom.com/). Autora: Amanda Guo (projeto de aluna, disciplina Typography & Interaction, Parsons).
- **G:** Big Type, Typographic, Typography, Type Foundry.
- **T:** página única com título em duas palavras, frase de abertura numerada em negrito, 3 links para subpáginas, um parágrafo e uma imagem GIF (texto alternativo: interface de software de fonte feita com Endlesstools). Fontes citadas no conteúdo: Sixtyfour, Workbench (ambas de inspiração em tela e pixel), Arial Narrow, Arial.
- **I:** mostra pesquisa acadêmica apresentada como site: pouco texto, uma figura, três caminhos. Une P2 (fontes de tela como acento) e P10 (pesquisa). Conversa com o perfil de estudante pesquisadora.
- **V?:** tudo o que é visual.

### R05 Under10Archive

- **Link:** [under10archive.com](https://under10archive.com/). Autor: Tasio Calvo.
- **G:** Black & White, Typographic, Entertainment, History, Music.
- **T:** cor de tema `#fdfdfd` (quase branco). Fontes citadas no conteúdo: ABC Bingo (Dinamo) e HAL Colant (HAL Typefaces). Estrutura: apresentação do acervo, contagem regressiva para a abertura, inscrição por e-mail, um programa com nomes, local e horário.
- **I:** acervo de pesquisa em preto e branco. Mais uma referência de P5 e P10.
- **V?:** se o fundo é claro mesmo (tudo indica que sim), tamanho da tipografia.

### R06 Il Capo Production

- **Link:** [ilcapoproduction.com](https://ilcapoproduction.com/). Autor: AUGE Experience.
- **G:** Big Type, Typographic, Animation & Moving Image, Movies.
- **T:** vídeo de abertura em tela cheia, lista de 5 projetos (título e cliente), contato e Instagram. Menu reduzido a "menu" e "Contacts". O texto dos rótulos vem duplicado no HTML ("ccoonnttaaccttss"), o que costuma indicar efeito de troca de letras no passar do mouse.
- **I:** a interface some para o conteúdo (vídeo) falar. O efeito de letra é **movimento no texto** (P8), mesmo padrão do Soren.
- **V?:** se o efeito é mesmo de rolagem de letra; tamanho do título.

### R07 DVTK

- **Link:** [dvtk.us](https://dvtk.us/). Autor: Tristan Bagot, com Bureau Antoine Roux.
- **G:** Typographic, Unusual Layout, Design & Art Direction, Technology. Título da página com setas: "DVTK →↓↑←".
- **T:** estúdio encerrado, site mantido como arquivo. Listas de publicações (com ano), palestras e aulas.
- **I:** arquivo em listas (P3, P10). As setas no título sugerem navegação por direção ou teclado, o que vale investigar para os easter eggs.
- **V?:** o "layout incomum" citado pela galeria é justamente o que não deu para ver. Prioridade na passada visual.

### R08 Openfield

- **Link:** [of.domains](https://of.domains/).
- **G:** Typographic.
- **T:** a página é quase toda **arte ASCII** (caracteres como ░, |, ponto e apóstrofo), com uma frase única dentro de uma caixa desenhada com caracteres.
- **I:** prova de que ASCII pode ser a imagem principal sem parecer terminal de programação: é ilustração feita de letra. Conversa direto com o sistema solar de caracteres do site atual.
- **V?:** escala, cor, se há animação.

### R09 stripe.dev

- **Link:** [stripe.dev](https://stripe.dev/).
- **G:** Monochrome, Typographic, Web & App Development.
- **T:** menu com **atalho de uma letra entre colchetes** antes de cada rótulo ("[B] Blog", "[E] Events", "[D] Docs"). Seções com barra ("/Featured Post", "/Statistics") e **contagem entre parênteses** ("Featured(20)", "Get help(4)", "Router(15)"). Lista com filtro e ordenação ("/Filter", "/Date /Name /Type"). Figuras geradas por código numeradas ("Fig. 1", "Fig. 2", "Fig. 42") com parâmetros de forma, ruído e torção. Texto curto, com humor de desenvolvedor.
- **I:** é a referência mais rica para **intuitivo**: o atalho aparece onde o rótulo está, a contagem diz o tamanho antes do clique, a lista se ordena. As "Fig. N" são arte com regra (P7) e servem de modelo para arte de projeto. Os parênteses conversam com `(thinkmadu)` e `(ajustes)` do site atual.
- **V?:** fontes, cor de destaque, como a figura se comporta.

### R10 Schemas of Uncertainty

- **Link:** [schemasofuncertainty.com](https://schemasofuncertainty.com/).
- **G:** Typographic.
- **T:** a página não entregou conteúdo sem navegador (provavelmente é montada por JavaScript).
- **I:** nenhuma. Pelo nome, é um projeto de pesquisa (P10), mas isso é palpite.
- **V?:** tudo. Prioridade na passada visual.

### R11 Geckeler Michels

- **Link:** [geckelermichels.com](https://www.geckelermichels.com/). Direção de arte: Daniel Schnitterbaum. Código: Artur Turkuli.
- **G:** Typographic, Portfolio, Furniture.
- **T:** a home **é o índice**: cerca de 60 projetos em linhas "Título, Categoria, Cliente, Ano", com cabeçalhos de coluna Name, Category, Client, Year, Office e +Img (indica ordenação e mostrar imagem sob demanda). Depois: contato, sobre, diário com "Load more", créditos. Fonte única declarada no rodapé: Oracle GM (Dinamo). Texto sóbrio e factual.
- **I:** o modelo mais puro de P3. Uma fonte só, uma tabela, e a imagem aparece só quando pedida. Mostra que "limpo" pode vir de **estrutura** (colunas alinhadas) e não de espaço vazio.
- **V?:** espaçamento das linhas, comportamento do +Img.

### R12 Maximilian Kaspar

- **Link:** [maximiliankaspar.com](https://www.maximiliankaspar.com/).
- **G:** Big Type, Minimal, Design & Art Direction, Personal, Portfolio. A galeria associa as fontes PP Neue Montreal e PP Neue Montreal Mono (Pangram Pangram), sem confirmação no site.
- **T:** o site bloqueia leitura automática; nada além da galeria.
- **I:** se as fontes da galeria estiverem certas, é mais um caso de par proporcional e mono da mesma família (P2).
- **V?:** tudo. Prioridade na passada visual.

## Lacunas para a passada visual

Em ordem de prioridade: R10 e R12 (nada lido), R07 (layout incomum), R02 e R03 (espessura do traço e estilo dos ícones, que ela citou), R01 (espaçamento, para medir o "limpo").

# Preferências

Registro rastreável do gosto visual da Madu. Cada item tem descrição, evidência, referências de origem, grau de confiança e status.

**Regra:** nenhum item muda para **validada** ou **rejeitada** sem confirmação explícita da Madu. Tudo o que eu deduzo entra como **hipótese**, mesmo quando a evidência é forte.

## Legenda

- **Status:** **declarada** (ela disse com essas palavras; é fato sobre o que ela disse, não sobre o alcance da regra), **hipótese** (dedução minha, a validar), **validada**, **rejeitada**.
- **Confiança:** baixa (1 ocorrência ou só interpretação), média (3 ou mais referências, ou 1 comentário dela mais referências), alta (comentário dela mais padrão recorrente mais confirmação).
- **Evidência:** códigos de [reference-index.md](reference-index.md) (M, T, G, I, V?) e comentários dela no arquivo de fluxos do figcraft (marcados **F**).

## 1. Declaradas

Ditas pela Madu. Valem como ponto de partida, não como regra de design: "limpo" e "intuitivo" são adjetivos e só viram regra nos critérios da seção 2.

| ID  | O que ela disse                                                                                                                                                                                                                                                                                                                                                                                                             | Onde                        | Data                |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- | ------------------- |
| D01 | Gosta de design responsivo, limpo, útil e intuitivo                                                                                                                                                                                                                                                                                                                                                                         | mensagem no projeto         | 28/11/2026          |
| D02 | Cores favoritas: preto, azul, roxo                                                                                                                                                                                                                                                                                                                                                                                          | mensagem no projeto         | 28/11/2026          |
| D03 | Gosta de patos (já são personagens do portfólio); é gamer; é estudante pesquisadora                                                                                                                                                                                                                                                                                                                                         | mensagem no projeto         | 28/11/2026          |
| D04 | Em R01: "gostei da organização visual limpa, sem detalhes extremamente elaborados e chamativos"                                                                                                                                                                                                                                                                                                                             | lista de referências        | 28/11/2026          |
| D05 | Em R02 e R03: "gostei das artes/ícones"                                                                                                                                                                                                                                                                                                                                                                                     | lista de referências        | 28/11/2026          |
| D06 | Está aberta a largar o visual de terminal "se você me mostrar algo melhor"                                                                                                                                                                                                                                                                                                                                                  | lista de referências        | 28/11/2026          |
| D07 | Quer easter eggs no site todo, páginas separadas de forma mais lógica e elementos visuais minimalistas (sem pressa)                                                                                                                                                                                                                                                                                                         | mensagem no projeto         | 28/11/2026          |
| D08 | Comentários no arquivo de fluxos (F): "aprimorar composição de tipografia" (frase da abertura com 4 linhas de mesmo peso); "traços muito finos"; "fonte muito grande" e "fonte deve ser menor que a do título" (sobre mim); "aprimorar essa arte, deixar ela mais detalhada"; "so precisa de um X" (janela de print); "essa tela precisa ser reformulada" e "o contato pode ser por email, linkedin ou instagram" (contato) | fluxos .figcraft, página 01 | antes de 28/11/2026 |

## 2. Hipóteses: o que "limpo" quer dizer na prática

Critérios mensuráveis tirados das referências. Cada um pode ser conferido numa tela com sim ou não.

| ID  | Critério                                                                                           | Evidência                                                                                                | Referências        | Confiança | Status   |
| --- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------ | --------- | -------- |
| L01 | Navegação principal com no máximo 3 ou 4 itens                                                     | T: 3 itens em R01, R03, R04; 2 em R06. M: D04 sobre R01                                                  | R01, R03, R04, R06 | média     | hipótese |
| L02 | Cada seção tem uma função só, e a home tem no máximo 5 a 7 seções                                  | T: R01 tem 5, R03 tem 7; contraexemplo R02 com 16                                                        | R01, R03, (R02)    | média     | hipótese |
| L03 | No máximo 3 famílias tipográficas, cada uma com papel fixo (título, texto, rótulo)                 | T: R03 usa Halibut, Switzer e Chivo Mono; R11 usa uma só                                                 | R03, R11, R12      | média     | hipótese |
| L04 | A interface é neutra e a cor forte mora no conteúdo (capa de projeto) ou num acento só             | T: cartões coloridos em R01; G: Black & White e Monochrome em R03, R05, R09                              | R01, R03, R05, R09 | média     | hipótese |
| L05 | Ornamento é traço ou ícone com regra (forma e tamanho repetidos), nunca brilho, sombra ou desfoque | T: linhas 150 x 151 e ícones 32 x 32 em R02. M: D04 ("sem detalhes chamativos")                          | R01, R02           | média     | hipótese |
| L06 | Hierarquia por tamanho e peso, com o texto de apoio claramente menor que o título                  | F: "fonte deve ser menor que a do título", "aprimorar composição de tipografia" (4 linhas de mesmo peso) | figcraft           | baixa     | hipótese |
| L07 | Traço visível: linhas e ícones com espessura suficiente para ler em tela pequena                   | F: "traços muito finos"                                                                                  | figcraft           | baixa     | hipótese |

## 3. Hipóteses: o que "intuitivo" quer dizer na prática

| ID  | Critério                                                                              | Evidência                                                                                                                         | Referências   | Confiança | Status   |
| --- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------- | --------- | -------- |
| I01 | Rótulo diz o destino com palavra literal (projetos, sobre, contato), não com metáfora | T: Work, About, Contact em R01 e R03; "menu" e "Contacts" em R06                                                                  | R01, R03, R06 | média     | hipótese |
| I02 | Lista de trabalhos como índice com colunas de metadado (nome, tipo, ano)              | T: colunas Name, Category, Client, Year em R11; "/Date /Name /Type" em R09                                                        | R03, R09, R11 | média     | hipótese |
| I03 | Contagem visível antes do clique ("projetos (6)")                                     | T: "Featured(20)", "Get help(4)" em R09                                                                                           | R09           | baixa     | hipótese |
| I04 | Atalho de teclado escrito ao lado do rótulo, e não só escondido                       | T: "[B] Blog", "[E] Events" em R09. Contexto: esquema de atalhos ainda pendente no Design System                                  | R09           | baixa     | hipótese |
| I05 | Status de disponibilidade logo no topo ("aberta a projetos", "procurando estágio")    | T: "Open to new projects" em R01 e R03                                                                                            | R01, R03      | média     | hipótese |
| I06 | Alvos clicáveis ficam parados; o movimento é do conteúdo, não do botão                | I: todas as navegações lidas são fixas. Princípio de usabilidade (alvo em movimento é mais difícil de acertar). Nenhuma fala dela | todas         | baixa     | hipótese |

## 4. Hipóteses: arte, cor, movimento e tom

| ID  | Hipótese                                                                                                                   | Evidência                                                                                                                               | Referências             | Confiança | Status   |
| --- | -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | --------- | -------- |
| H01 | A tipografia é a principal fonte de identidade (mais que foto ou ilustração)                                               | G: Typographic ou Big Type em 11 de 12                                                                                                  | R01, R03 a R12          | alta      | hipótese |
| H02 | A estética de terminal agrada como **camada** (rótulo, figura ASCII, atalho), não como ambiente inteiro                    | T: ASCII só na abertura em R03; mono só na interface em R03; ASCII como ilustração em R08. M: D05 sobre R03, D06                        | R03, R04, R08, R09, R12 | média     | hipótese |
| H03 | A arte que agrada é **gerada ou geométrica com regra** (ASCII, figura paramétrica, traço repetido, ícone de tamanho único) | T: R02, R03, R08, R09. M: D05                                                                                                           | R02, R03, R04, R08, R09 | média     | hipótese |
| H04 | Detalhe é bem-vindo **dentro da arte**, mas não na interface em volta                                                      | M: D04 ("sem detalhes elaborados") contra F ("deixar ela mais detalhada"). I: as duas falas só fecham se forem sobre camadas diferentes | R01, figcraft           | baixa     | hipótese |
| H05 | Fundo preto com um acento frio (azul ou roxo) funciona melhor que preto e branco puro                                      | M: D02. Contra: R03, R05, R09 são preto e branco, e R05 parece ser claro                                                                | R03, R05, R09           | baixa     | hipótese |
| H06 | Movimento agrada quando está no texto e no passar do mouse (rolagem de letra), curto                                       | T: "text-roll link hovers" em R03; letras duplicadas em R06                                                                             | R03, R06                | baixa     | hipótese |
| H07 | O site pode se apresentar como acervo de pesquisa (índice, figura, nota) e não como vitrine                                | T: R04 é pesquisa de aluna; R05 e R07 são arquivos. D03                                                                                 | R04, R05, R07, R10      | média     | hipótese |
| H08 | Texto curto, em primeira pessoa, com algum humor                                                                           | T: R01, R03, R09                                                                                                                        | R01, R03, R09           | média     | hipótese |

## 5. Inconsistências para conversar

1. **Detalhe sim ou não.** Em R01 ela elogia a ausência de "detalhes extremamente elaborados", e no figcraft pede para "deixar [a arte] mais detalhada". H04 propõe que uma fala vale para a interface e a outra para a arte. Precisa confirmar.
2. **Traço fino.** Ela gostou da arte de R02, que é feita de linhas, e criticou "traços muito finos" no figcraft. Ou as linhas de R02 são mais grossas que as do site atual, ou o problema era outro. Só a passada visual resolve.
3. **Preto e branco ou preto com cor.** As referências de site inteiro são quase todas monocromáticas, mas as cores favoritas dela incluem azul e roxo. H05 fica com confiança baixa até ela ver as duas opções lado a lado.
4. **Metáfora na navegação.** A abertura atual (sistema solar, planetas em órbita) é uma metáfora espacial com alvos que se movem. Nenhuma das 12 referências usa navegação em movimento. Isso não prova que ela não gosta, mas é a maior distância entre o site atual e as referências.

## 6. Como validar

Para cada hipótese, a forma mais barata de testar é mostrar duas versões da mesma tela que só diferem nela. Prioridade: H02 (decide se o terminal fica), H04 e L05 (decidem o nível de detalhe), H05 (decide a paleta).

## 7. Rodada de demos (28/11/2026)

Ela avaliou cinco telas completas ([demos](https://claude.ai/artifact/DUZDEpAaCmJGtydp8f1VZG), artifact privado) e deixou reação e comentário. Código de evidência novo: **DM** (comentário nas demos).

### Declaradas nesta rodada

| ID  | O que ela disse ou escolheu                                                                                                     | Tela    |
| --- | ------------------------------------------------------------------------------------------------------------------------------- | ------- |
| D09 | Favorita: caderno de figuras. "Gostei de toda a tela": composição dos cards e animação ao passar o mouse                        | 3       |
| D10 | Quer **arte ASCII** (como nas referências) no lugar das figuras desenhadas em linha, com uma animação parecida                  | 3       |
| D11 | A tipografia do nome e da frase pode ser diferente, para dar destaque                                                           | 3       |
| D12 | O pato em traço "não é bonito"; o **pato em pixel** agradou                                                                     | 3 e 1   |
| D13 | Gostou do nome na barra de cima, dos **atalhos destacados** na barra e dos contatos no rodapé                                   | 1       |
| D14 | A ideia de arte ASCII no topo é boa, mas aquela arte não agradou: pede arte ou animação mais elaborada. "quack? tente ~" é fofo | 2       |
| D15 | Não gostou das telas com terminal como estrutura (2 e 4; a 4 é "nada extraordinário"). A listagem da 5 serve para o celular     | 2, 4, 5 |
| D16 | Sugestão: a constelação atual, pequena, no topo "só pra dar um charme", e o conteúdo estruturado no scroll                      | geral   |

### Efeito nas hipóteses (proposta, a validar)

| Hipótese | Efeito                                                                                                               | Proposta             |
| -------- | -------------------------------------------------------------------------------------------------------------------- | -------------------- |
| H02      | Reforçada e precisada: ASCII, atalhos e console agradam (D10, D13, D14); terminal como estrutura da página não (D15) | mover para validada  |
| H03      | Refinada: a arte gerada que agrada é **ASCII**, não figura em traço (D10)                                            | reescrever e validar |
| H04      | Reforçada: aceita a interface contida da tela 3 e pede arte mais elaborada (D09, D14)                                | mover para validada  |
| H05      | Reforçada: a favorita é preta com azul e roxo (D09)                                                                  | mover para validada  |
| I04      | Reforçada: atalhos destacados na barra (D13)                                                                         | mover para validada  |
| L05      | Precisada: ornamento de traço fino no pato foi rejeitado (D12); pixel funciona                                       | manter hipótese      |
| A06      | Sem conflito: a constelação que ela sugeriu é pequena e fixa, não é alvo em movimento                                | manter hipótese      |

Aplicado na **versão 2** das demos: cards da tela 3 com figuras ASCII animadas, barra com nome e atalhos destacados, pato em pixel, console e "quack? tente ~", lista no celular, constelação pequena no topo e três opções de tipografia para nome e frase (pontos, tamanhos mistos, serifa).

## 8. Rodada da versão 2 (28/11/2026)

Ela comentou a versão 2 das demos. Favorita: versão 2. Tipografia escolhida para nome e frase: **serifa**.

### Declaradas nesta rodada

| ID  | O que ela disse ou escolheu                                                                                                            | Parte       |
| --- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| D17 | Atalho no formato "[p] projetos". Sem linha embaixo do atalho, só destaque visual                                                      | atalhos     |
| D18 | Constelação: posição e planetas bons. Quer **fundo de estrelas** parecido com o site de hoje, alguma animação e uma luz de fundo suave | constelação |
| D19 | Arte ASCII: a ideia é boa, mas deve ser **mais delicada**. Os caracteres de fundo e as animações ficam                                 | figuras     |
| D20 | A composição dos cards é bonita. O card do pato deve ter um **pato em pixel** bonito, detalhado e ao mesmo tempo clean                 | cards       |
| D21 | Tentar encaixar patos nos cards de pesquisa e sobre                                                                                    | seções      |
| D22 | No celular, a constelação fica centralizada                                                                                            | celular     |
| D23 | Tipografia do nome e da frase: serifa                                                                                                  | tipografia  |

### Efeito nas hipóteses (proposta, a validar)

| Hipótese | Efeito                                                                                                      | Proposta            |
| -------- | ----------------------------------------------------------------------------------------------------------- | ------------------- |
| H04      | Reforçada de novo: arte detalhada (pato em pixel) dentro de interface limpa (D20); delicadeza na arte (D19) | mover para validada |
| A02      | Sem conflito direto: ela pediu animação e luz de fundo, mas "suave". Brilho pulsante forte segue em aberto  | manter hipótese     |
| L05      | Precisada: traço do ASCII deve ser leve (D19), mas não fino a ponto de sumir (A05)                          | manter hipótese     |

Aplicado na **versão 3** das demos: atalhos "[p] projetos" com fundo destacado e sem sublinhado; constelação com campo de estrelas em caracteres que piscam, luz radial suave, linhas pontilhadas que fluem e uma lua em órbita (parada com movimento reduzido); ASCII com rampa mais leve (" .·:;+\*") e peso 300; pato em pixel 20x16 no card da Fig. 0; patinhos com lupa (pesquisa) e coração (sobre); serifa como padrão.

## 9. Rodada da versão 3 (28/11/2026)

Ela comentou a versão 3 e mandou um print de como quer o destaque do atalho.

### Declaradas nesta rodada

| ID  | O que ela disse ou escolheu                                                                                       | Parte       |
| --- | ----------------------------------------------------------------------------------------------------------------- | ----------- |
| D24 | Ficam: pato e nome na barra de cima, fundo de estrelas da constelação no topo, composição dos cards               | geral       |
| D25 | ASCII ainda mais delicado: "quase se assemelhe a um desenho"                                                      | figuras     |
| D26 | Na constelação, "(ajustes)" não pisca: fica parado                                                                | constelação |
| D27 | A arte dos patos vai ser gerada com ajuda de um repositório (link ainda não enviado)                              | patos       |
| D28 | Destaque do atalho como no print: "[p]" com colchetes dentro de uma caixa de fundo azul escuro e texto azul claro | atalhos     |
| D29 | Ideia: página inicial só com a frase e a constelação; ao rolar, uma animação leva até os cards                    | estrutura   |

### Efeito nas hipóteses (proposta, a validar)

| Hipótese | Efeito                                                                                                        | Proposta        |
| -------- | ------------------------------------------------------------------------------------------------------------- | --------------- |
| H03      | Precisada de novo: o ASCII que agrada é traço de desenho (caractere que segue a direção da linha), não mancha | reescrever      |
| A02      | Reforçada em parte: o rótulo central piscando incomodou (D26). Movimento bom é o lento e de fundo             | manter hipótese |
| A06      | Sem conflito: os cards entram uma vez ao rolar e depois ficam parados                                         | manter hipótese |

Aplicado na **versão 4** das demos: figuras ASCII desenhadas com `/ \ | - _` conforme a direção da curva, numa grade de 48x24, que se desenham sozinhas quando entram na tela; "(ajustes)" e o ponto central parados; atalho "[p]" em caixa azul escura com texto azul claro, sem fundo no link; abertura com frase, constelação maior e céu de estrelas ocupando a tela, com "role para ver os projetos" e cards que sobem em sequência ao rolar (tudo parado com movimento reduzido). Os patos seguem os da versão 3 até chegar o repositório.

## 10. Rodada da versão 4 (28/11/2026)

### Declaradas nesta rodada

| ID  | O que ela disse ou escolheu                                                                                   | Parte   |
| --- | ------------------------------------------------------------------------------------------------------------- | ------- |
| D30 | O fundo de estrelas da constelação se repete na página toda, de forma mais discreta                           | fundo   |
| D31 | Quer estilos diferentes de arte para os cards, para escolher                                                  | figuras |
| D32 | Os patos seguem o método de pixel art 16-bit de [kirupa/pixelperfect](https://github.com/kirupa/pixelperfect) | patos   |
| D33 | Contatos do rodapé sem sublinhado                                                                             | rodapé  |

Aplicado na **versão 5** das demos: céu de caracteres em três camadas bem apagadas atrás da página inteira, com poucas estrelas piscando; seletor "Arte dos cards" com quatro estilos (desenho ASCII, pontilhado, constelação, pixel), gravado em `escolha/arte`; patos novos desenhados pelo método do repositório (ver [patos.md](patos.md)); contatos do rodapé sem sublinhado.

## 11. Rodada da versão 5 (28/11/2026)

| ID  | O que ela disse ou escolheu                                                                                         | Parte   |
| --- | ------------------------------------------------------------------------------------------------------------------- | ------- |
| D34 | Quer usar **dithering** ou **halftone** na arte dos cards; pediu prévias                                            | figuras |
| D35 | Os patos são pixel art (leitura: o pato da Fig. 0 e os das seções ficam em pixel, seja qual for o estilo dos cards) | patos   |
| D36 | Escolheu **halftone (pontos)** para os cards e marcou a versão 5 como favorita. Pediu cores mais suaves             | figuras |

Aplicado na versão 5 das demos: quatro estilos novos no seletor "Arte dos cards", todos animados e com a figura se desenhando ao entrar na tela. **Dithering (Bayer)** usa uma matriz 4x4 de limiar fixo, que dá textura em grade. **Dithering (Atkinson)** espalha o erro para os vizinhos, como no Mac clássico, e deixa o traço limpo, quase sem meio-tom. **Halftone (pontos)** usa círculos que crescem com a intensidade, em grade intercalada. **Halftone (linhas)** usa linhas horizontais que engrossam com a intensidade. As quatro leem a mesma imagem de base: a curva da figura com um brilho suave em volta.

Depois da escolha (D36): o halftone ganhou quatro opções de cor, gravadas em `escolha/corHalftone`. São elas: lavanda suave, azul suave, névoa (cinza lavanda) e a de antes. Nas três suaves, cada pato de cor fica num tom só, e a força do ponto vem do tamanho e da opacidade, sem branco nem mistura de azul com roxo.

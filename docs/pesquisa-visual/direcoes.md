# Direções visuais propostas

Três alternativas ao visual de terminal, tiradas das referências de [reference-index.md](reference-index.md) e dos critérios de [preferences.md](preferences.md). Nenhuma está escolhida. Esboço visual das três, com o mesmo conteúdo: [Direções do portfólio thinkmadu](https://claude.ai/artifact/LorwHThyLLTCYrNgc4PYwb) (artifact privado).

| Direção                     | Ideia                                                                                                                                                  | Referências de origem   | A favor                                                                                       | Contra                                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **A. Índice**               | Home com uma frase e o índice de projetos ordenável (nome, área, ano). Uma família tipográfica, mono só em atalho e contagem, um acento azul           | R11, R09, R01, R07, R05 | A que mais cumpre L01 a L05 e I01 a I05; barata; cresce com os projetos                       | Formato muito comum; personalidade depende do pato e dos easter eggs; índice com poucos projetos parece vazio           |
| **B. Terminal como camada** | Mono só na barra, nos rótulos e nos atalhos; ASCII só na abertura; texto corrido em Atkinson Hyperlegible; nome em Familjen Grotesk; grafite e lavanda | R03, R08, R09, R04      | Reaproveita código e identidade; resolve a pendência "mono ou Atkinson no corpo"; menu parado | Precisa de regra escrita para a mono não voltar a ocupar tudo; é evolução, não troca                                    |
| **C. Caderno de figuras**   | Cada projeto vira uma "Fig. N" gerada por parâmetros; ícones e pato em traço de mesma espessura; preto com azul (ação) e roxo (arte)                   | R09, R02, R03, R04, R10 | A identidade mais própria; usa a arte e os ícones que ela elogiou; une pesquisa e jogo        | A mais cara; maior risco de A01 (chamativo); canvas animado custa CPU; figura abstrata precisa de bom texto alternativo |

## Válido para as três

- **Arquitetura:** início, projetos (índice e estudo de caso, como o Ordo), pesquisa, sobre, contato (e-mail, LinkedIn, Instagram). É a dos fluxos do figcraft e responde ao pedido de páginas mais lógicas.
- **A é estrutura, B e C são pele.** O índice de A combina com a camada de terminal de B ou com as figuras de C.
- **Easter eggs:** A usa atalhos visíveis, coluna escondida e 404 do pato; B usa um console aberto pela tecla `~`; C usa figuras que mudam ao arrastar e uma "Fig. 0" que desenha o pato.
- **Desempenho e segurança:** qualquer uma precisa caber nas regras de `docs/seguranca-e-desempenho.md` (sem estilo inline, animação por `transform` e `opacity`, `prefers-reduced-motion`, orçamento de fontes).

## Perguntas para a Madu

1. Qual chega mais perto, ou qual mistura?
2. O brilho pulsante dos planetas é um "detalhe chamativo" (A01, A02)?
3. "Deixar a arte mais detalhada" e "sem detalhes elaborados" falam de camadas diferentes (H04)?
4. Preto com azul e roxo, ou preto e branco com um acento só (H05)?

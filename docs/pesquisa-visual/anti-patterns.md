# Antipadrões

O que a Madu não gosta, ou o que tudo indica que ela evitaria. Mesmas regras de [preferences.md](preferences.md): nada vira **validado** sem ela confirmar.

| ID  | Antipadrão                                                                                   | Evidência                                                                                                                                                                                                         | Confiança           | Status    |
| --- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --------- |
| A01 | Detalhes extremamente elaborados e chamativos na interface                                   | M: comentário sobre R01, com essas palavras                                                                                                                                                                       | alta (para a frase) | declarado |
| A02 | Brilho, sombra grande ou desfoque animados como enfeite                                      | I: leitura concreta de A01. Ligação com o site atual: o pulso de brilho dos planetas usa `text-shadow` animado e responde por cerca de 78% da CPU da abertura (ver `docs/seguranca-e-desempenho.md`, pendência 1) | baixa               | hipótese  |
| A03 | Página longa de vendas: muitos itens de menu, muitas seções, contadores e parallax           | I: R02 tem 7 itens de menu e 16 seções; ela elogiou só a arte e os ícones dele, não a estrutura. Ela não disse que não gosta                                                                                      | baixa               | hipótese  |
| A04 | Texto de apoio do mesmo tamanho (ou maior) que o título; linhas de mesmo peso sem hierarquia | F: "fonte muito grande", "fonte deve ser menor que a do título", "aprimorar composição de tipografia"                                                                                                             | baixa               | hipótese  |
| A05 | Traço fino demais para ler                                                                   | F: "traços muito finos"                                                                                                                                                                                           | baixa               | hipótese  |
| A06 | Alvo clicável que se move sozinho                                                            | I: princípio de usabilidade; nenhuma referência usa. Ela nunca reclamou disso                                                                                                                                     | baixa               | hipótese  |

| A07 | Ícone e personagem em traço de contorno (o pato em linha) | DM: "o ícone de pato não é bonito" (tela 3); o pato em pixel agradou | alta (para o pato) | declarado |
| A08 | Terminal como estrutura da página inteira (barra, rótulos e seções todos em modo terminal) | DM: não gostou das telas 2 e 4 | média | hipótese |
| A09 | Arte ASCII simples e parada | DM: na tela 2, "a aparência dessa arte não me agradou (poderia ser uma animação/arte mais elaborada)" | média | hipótese |

## Pergunta aberta

A02 é a mais útil de confirmar agora: se ela considera o brilho pulsante dos planetas "chamativo", resolver o antipadrão também resolve a maior pendência de desempenho do site.

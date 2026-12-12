# Jogo da Velha com Minimax

Este projeto é um aplicativo Android de jogo da velha 3x3 em que o jogador enfrenta a CPU. A CPU utiliza a técnica de inteligência artificial **Minimax** para analisar as jogadas possíveis e escolher uma movimentação estratégica.

O projeto foi construído em **Java** para uma **versão antiga do Android**. O código configura o SDK de compilação e destino com a API 17, compatível com Android 4.2 (Jelly Bean), e utiliza uma estrutura de projeto Android tradicional.

## O que é a técnica Minimax?

Minimax é um algoritmo de decisão usado em jogos de dois participantes, nos quais os jogadores se alternam e um busca vencer enquanto o outro tenta impedir essa vitória. Ele constrói uma árvore com os estados possíveis do jogo a partir da jogada atual.

Em cada estado, o algoritmo atribui uma pontuação ao resultado: vitória da CPU, derrota da CPU ou empate. Nas jogadas da CPU, usa a estratégia de **maximização**, escolhendo o cenário com maior pontuação; nas jogadas do adversário, considera a melhor resposta possível para o adversário por meio da **minimização**. Dessa forma, o aplicativo simula os próximos movimentos e escolhe a jogada que oferece o melhor resultado, mesmo considerando as melhores respostas do usuário.

No jogo da velha, o Minimax pode explorar todas as partidas possíveis. Como existem apenas nove posições, a CPU consegue encontrar uma jogada que garante empate ou vitória, caso o usuário permita.

## Opção de passar a vez

O aplicativo permite passar a vez ao iniciar uma partida. Quando o usuário escolhe essa opção, a CPU faz o primeiro movimento.

Nesse caso, os papéis da árvore de possibilidades são invertidos: a maximização passa a representar o jogador da CPU e a minimização representa o usuário. Por isso, a geração da árvore considera o jogador que começa a partida.

## Imagens

> Tela inicial:

<img src="https://github.com/lucasmlima08/VelhaMinimax/blob/master/img_inicio.png" width="250" />

> Empate:

<img src="https://github.com/lucasmlima08/VelhaMinimax/blob/master/img_empate.png" width="250" />

> "O" venceu:

<img src="https://github.com/lucasmlima08/VelhaMinimax/blob/master/img_vitoria.png" width="250" />

> "X" venceu:

<img src="https://github.com/lucasmlima08/VelhaMinimax/blob/master/img_derrota.png" width="250" />

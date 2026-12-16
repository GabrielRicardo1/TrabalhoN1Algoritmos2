# Labirinto em C

Jogo de labirinto no terminal, feito como trabalho N1 de Algoritmos II (Sistemas de Informação, Uniavan). Parti de um código-base do professor e acrescentei pontuação, bombas, cores, efeitos sonoros e desenhos em ASCII.

O jogo é inspirado num passatempo de tabuleiro de Moçambique, em que as peças avançam pelo labirinto num sistema de par ou ímpar.

## Regras

| Símbolo | Significado |
|---|---|
| `@` | posição do jogador |
| `0` | caminho livre |
| `X` | parede, não dá para atravessar |
| `!` | bomba, tira pontos |
| `O` | saída, objetivo do jogo |

## O que o código usa

- Matriz 10x10 para o cenário, redesenhada a cada rodada
- Condicionais para validar os movimentos e bloquear paredes
- Leitura de direção pelo teclado com `scanf`
- Cores com sequências ANSI e som com `\a`, para continuar em C padrão sem bibliotecas do Windows

## Como jogar

```bash
gcc labirinto.c -o labirinto
./labirinto
```

O efeito sonoro depende do terminal; em alguns ele vira só um bipe simples.

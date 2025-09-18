# Projeto NeanderWin: Soma de Dois Números

## Autor
Kathly Paola

## Data
18-09-2025

## Descrição
Este projeto foi desenvolvido no NeanderWin e realiza a soma de dois números armazenados na memória. 
O resultado é guardado na posição 2 da memória.

O programa funciona da seguinte forma:
1. O acumulador (AC) carrega o valor da posição 0 (NUM_A).
2. Soma o valor da posição 1 (NUM_B) ao acumulador.
3. Armazena o resultado na posição 2 da memória.
4. O programa termina com a instrução `HLT`.

### Código do Programa

```assembly
ORG 0
LDA 0        ; Carrega o valor de NUM_A no acumulador
ADD 1        ; Soma o valor de NUM_B ao acumulador
STA 2        ; Armazena o resultado em RESULTAD

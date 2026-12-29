# A matemática

[Wiki](Home.md) · Próxima: [Código e ajustes](02-codigo-e-ajustes.md)

## A matriz

$$P = \begin{bmatrix} 0{,}80 & 0{,}15 & 0{,}05 \\ 0{,}20 & 0{,}60 & 0{,}20 \\ 0{,}25 & 0{,}25 & 0{,}50 \end{bmatrix}$$

Linhas são o tempo de hoje; colunas, o de amanhã, na ordem ensolarado, nublado, chuvoso. Cada linha soma 1, porque alguma coisa vai acontecer.

## Vários dias à frente

A chance daqui a *n* dias é o estado de hoje multiplicado por $P^n$. Partindo de um dia de sol:

| Dias à frente | Ensolarado | Nublado | Chuvoso |
| --- | ---: | ---: | ---: |
| 1 | 80,0% | 15,0% | 5,0% |
| 2 | 68,3% | 22,3% | 9,5% |
| 3 | 61,4% | 26,0% | 12,6% |
| 7 | 53,2% | 30,0% | 16,8% |
| 14 | 52,2% | 30,4% | 17,4% |

## Longo prazo

![Distribuição de longo prazo](../imagens/longo-prazo.webp)

Os números param de mudar perto de 52,2%, 30,4% e 17,4%. Essa é a distribuição estacionária, a solução de $\pi P = \pi$: 12/23, 7/23 e 4/23. O dia inicial deixa de fazer diferença.

O programa não calcula essas tabelas: ele sorteia uma sequência possível. As contas acima vêm da mesma matriz.

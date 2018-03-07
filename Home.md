# Summary

| Network Name | Value (%) | Value Loss | Policy (%) | Policy Loss | L2 Loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline | 53.98% | 0.99 | 26.33% | 3.06 | 798.30 |
| Embedding _(1)_ | 0.00% | 0.00 | 0.00% | 0.00 | 0.00 |
| Embedding _(2)_ | 0.00% | 0.00 | 0.00% | 0.00 | 0.00 |
| Embedding _(4)_ | 0.00% | 0.00 | 0.00% | 0.00 | 0.00 |
| Embedding _(8)_ | 0.00% | 0.00 | 0.00% | 0.00 | 0.00 |
| Embedding _(16)_ | 0.00% | 0.00 | 0.00% | 0.00 | 0.00 |
| Embedding _(32)_ | 0.00% | 0.00 | 0.00% | 0.00 | 0.00 |

## Baseline

A neural network trained with only the five basic features, that I would consider the minimum necessary to do any predictions, and can therefore serve as a baseline to determine if adding any feature or layer is actually useful.

1. If the current player is black.
2. If the current player is white.
3. If each vertex contains a stone that belongs to the current player.
4. If each vertex contains a stone that belongs to the opponent.
5. If each vertex does not contain a stone.

## Pattern embedding

Instead of representing each vertex as a binary pattern we can use an embedding to represent the pattern around each vertex, this will allow the neural network to learn its own features:

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)

How wide the embedding should be is an open question, I suggest we run several experiments to determine which gives the best accuracy.

## Liberty embedding

Another important feature to include is the number of liberties each group has, this is very useful because it acts as a boost to the peripheral vision of the neural network, allowing it to see wider than it _should_. A natural way of including the liberty count is as an embedding:

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)
4. Embedding for the number of liberties of each vertex (for the current player)
5. Embedding for the number of liberties of each vertex (for the opponent)

## Ko

The network can already handle ko to some extend, but a quick and dirty _fix_ for the neural network is to include a global feature that specifies whether a ko is active, and then provide a one-hot feature the tells the network where the ko occurred (so it can decide whether it is worth it):

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)
4. Embedding for the number of liberties of each vertex (for the current player)
5. Embedding for the number of liberties of each vertex (for the opponent)
6. If any move violates the super-ko rule
7. If playing a stone at each vertex violates the super-ko rule

## Ladders

TODO

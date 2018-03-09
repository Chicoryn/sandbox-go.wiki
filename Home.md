# Summary

| Network Name | Value (%) | Value Loss | Policy (%) | Policy Loss | L2 Loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline | 53.98% | 0.99 | 26.33% | 3.06 | 798.30 |
| Pattern Embedding _(8)_ | 53.91% | 0.99 | 32.56% | 2.86 | 620.80 |
| Pattern Embedding _(16)_ | 56.28% | 1.00 | 33.85% | 2.88 | 615.30 |
| Pattern Embedding _(32)_ | 57.55% | 0.97 | 30.80% | 2.83 | 628.10 |
| Pattern Embedding _(64)_ | 57.28% | 0.96 | 29.71% | 2.87 | 634.10 |
| Liberty Embedding _(16)_ | 00.00% | 0.00 | 00.00% | 0.00 | 000.00 |
| Liberty Embedding _(32)_ | 00.00% | 0.00 | 00.00% | 0.00 | 000.00 |

Each measurement is taken from the last step using a smoothing coefficient of _0.9_.

## Baseline

A neural network trained with only the five basic features, that I would consider the minimum necessary to do any predictions, and can therefore serve as a baseline to determine if adding any feature or layer is actually useful.

1. If the current player is black.
2. If the current player is white.
3. If each vertex contains a stone that belongs to the current player.
4. If each vertex contains a stone that belongs to the opponent.
5. If each vertex does not contain a stone.

### Experimental results

Results are pretty bad, they should be better than this. The regularization might be the cause since we are running with a fairly high regularization coefficient `r = 8e-4`, but this is in-line with what AlphaZero used per element:

```
19 * (3 * 3 * 256 * 256) * 1e-4 = c
=> c = 1120.6656

9 * (3 * 3 * 128 * 128) * r = 1120.6656
=> r = 8.444444e-04
```

I am doubtful about running for more iterations, but it might be desirable to lower the learning rate.

## Pattern embedding

Instead of representing each vertex as a binary pattern we can use an embedding to represent the pattern around each vertex, this will allow the neural network to learn its own features:

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)

How wide the embedding should be is an open question, I suggest we run several experiments to determine which gives the best accuracy.

### Experimental results

It is unclear why the embedding results in so much lower of an L2 loss, which is probably the main cause for the lack of any significant improvement in accuracy. That said, as the number of embedding elements increase we start getting interesting results where we approaching 60% value accuracy (which is much more important than policy accuracy).

The sweet spot at the moment seems to be 32 embedding, which leaves plenty of room for other features we want to add.

## Liberty embedding

Another important feature to include is the number of liberties each group has, this is very useful because it acts as a boost to the peripheral vision of the neural network, allowing it to see wider than it _should_. A natural way of including the liberty count is as an embedding:

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)
4. Embedding for the number of liberties of each vertex (for the current player)
5. Embedding for the number of liberties of each vertex (for the opponent)

### Experimental results

TODO

## Ko

The network can already handle ko to some extend, but a quick and dirty _fix_ for the neural network is to include a global feature that specifies whether a ko is active, and then provide a one-hot feature the tells the network where the ko occurred (so it can decide whether it is worth it):

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)
4. Embedding for the number of liberties of each vertex (for the current player)
5. Embedding for the number of liberties of each vertex (for the opponent)
6. If any move violates the super-ko rule
7. If playing at each vertex would violate the super-ko rule.

### Experimental results

TODO

## Ladders

TODO

### Experimental results

TODO

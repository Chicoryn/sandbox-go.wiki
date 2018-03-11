# Summary

**These measurements were done with batch normalization with the wrong channel axis, so results are questionable.**

| Network Name | Value (%) | Value Loss | Policy (%) | Policy Loss | L2 Loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| dream-go | 64.11% | 0.86 | 59.52% | 1.41 | 558.3 |
| Baseline | 53.98% | 0.99 | 26.33% | 3.06 | 798.3 |
| `P08B032` | 53.91% | 0.99 | 32.56% | 2.86 | 620.8 |
| `P16B032` | 56.28% | 1.00 | 33.85% | 2.88 | 615.3 |
| `P32B032` | 57.55% | 0.97 | 30.80% | 2.83 | 628.1 |
| `P32B256` | 62.47% | 0.89 | 37.62% | 2.47 | 483.2 |
| `P32B256-X` | 61.30% | 0.90 | 19.42% | 3.39 | 652.7 |
| `P64B032` | 57.28% | 0.96 | 29.71% | 2.87 | 634.1 |
| `P64B256` | 60.73% | 0.90 | 38.40% | 2.40 | 485.0 |
| `P32L08B032` | 56.84% | 0.98 | 32.80% | 2.80 | 664.3 |
| `P32L16B032` | 52.40% | 1.00 | 28.44% | 2.92 | 646.5 |
| `P32I08B256` | 60.31% | 0.89 | 36.87% | 2.53 | 497.2 |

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

## Pattern embedding (P)

Instead of representing each vertex as a binary pattern we can use an embedding to represent the pattern around each vertex, this will allow the neural network to learn its own features:

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)

How wide the embedding should be is an open question, I suggest we run several experiments to determine which gives the best accuracy.

### Experimental results

It is unclear why the embedding results in so much lower of an L2 loss, which is probably the main cause for the lack of any significant improvement in accuracy. That said, as the number of embedding elements increase we start getting interesting results where we approaching 60% value accuracy (which is much more important than policy accuracy).

The sweet spot at the moment seems to be 32 embedding, which leaves plenty of room for other features we want to add.

## Liberty embedding (L)

Another important feature to include is the number of liberties each group has, this is very useful because it acts as a boost to the peripheral vision of the neural network, allowing it to see wider than it _should_. A natural way of including the liberty count is as an embedding:

1. If the current player is black.
2. If the current player is white.
3. Embedding for the 3×3 pattern around each vertex (normalized for the current player)
4. Embedding for the number of liberties of each vertex (for the current player)
5. Embedding for the number of liberties of each vertex (for the opponent)

### Experimental results

The results when including liberties are worse than without. This is weird since at worse they should be the same as the _pattern (32)_ variance since it can choose to ignore the liberty features. Some potential reasons as for why it is worse:

* ~~~There is some bug in the liberty code, in which case it makes sense it does not work.~~~
* The liberties does not contribute any useful information that the pattern does not already contain.

The second reason is a bit alarming since there is only so much information you can extract from a 3×3 pattern, mostly whether a stone is in atari, so that would suggest the liberties are severely underutilized.

## Liberty binary features (I)

Since realistically we do not really care about a groups liberty count beyond about eight (with some exceptions), and an embedding of only eight values is pretty silly as the first convolutional layer can just do the embedding internally. There is also some question about the _true_ number of liberties a group has since the current liberty count only counts strongly connected groups, which is not entirely correct.

This is in response to embedded liberties seemingly not working or helping.

## Experimental results

This is also worse than without them. Very confusing.

## Double policy head

It has been observed in several studies that one can improve the performance of a neural networks by forcing it to make additional predictions that requires the network to under what you think are key concepts. In Go one can consider several such features that a human intuitively makes as they consider the next move:

1. What will be the opponents response to this move?
1. What is the status of each stone (dead / alive)?

Unfortunately because our game records are stored as SGF files we do not have direct access to these features, but we can implement (1).

### Experimental results

TODO

## Batch size (B)

The training batch size is a very important hyper parameter that generally act as a sort of step boost. The theoretically ideal batch size is one, but you will need to compensate with a lot lower training rate and more t
training step to converge.

If during these experiments no batch size is mentioned then a batch size of 32 has been used that experiment.

### Experimental results

Increasing the batch size from 32 to 256 results in much better results that are fairly close to what I have historically achieved when training neural network to predict go moves. The training is also more stable, as one would expect due to all of the averaging of gradients.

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

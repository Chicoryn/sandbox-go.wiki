| Network Name | Value (%) | Value Loss | Policy (%) | Policy Loss | L2 Loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| `dream-go` | 64.11% | 0.86 | 59.52% | 1.41 | 558.3 |
| `baseline` `0ff3258` | 68.07% | 0.77 | 27.15% | 2.80 | 174.8 |
| `liberty` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p16` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p32` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p32l08` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p32l16` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p64` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |

Each measurement is taken from the last step using a smoothing coefficient of _0.9_, and batch size of _512_. The _L2 Loss_ is only computed based on the residual blocks and the upsampling layer, the value and policy head are not included.

Getting the training to be stable has proven difficult, the main issue seems to lie in initialization as before the following adjustments about two out of three times the _Value Head_ collapsed into always predicting zero and very rarely even the policy head would collapse:

* Decreasing the initial learning rate from 0.1 to 0.01.
* Orthogonal and [layer-sequential unit-variance (LSUV)](https://arxiv.org/abs/1511.06422) initialization of the convolution layers.
* Orthogonal uniform initialization of the linear layers.
* [Clipping the gradients by the global norm](https://arxiv.org/abs/1211.5063).
* [Re-scale each residual block](https://arxiv.org/abs/1702.08591) by `1 / sqrt(L)`

## Baseline

A neural network trained with only the five basic features, that I would consider the minimum necessary to do any predictions, and can therefore serve as a baseline to determine if adding any feature or layer is actually useful.

1. If the current player is black.
2. If the current player is white.
3. If each vertex contains a stone that belongs to the current player.
4. If each vertex contains a stone that belongs to the opponent.
5. If each vertex does not contain a stone.

## Pattern 3×3

A neural network trained with a embedding for the 3×3 pattern surrounding each vertex. This should be better than the baseline because the embedding allows the neural network to essentially do one convolution layer _for free_:

1. If the current player is black.
2. If the current player is white.
3. Embedding of the 3×3 pattern for each vertex.

### Initialization

It is possible to initialize the embeddings randomly, but that is a bit unnecessary since that would prolong the training for quite a bit if it has to determine the value for another _725,280_ parameters (for comparison the residual blocks has a total of _1,316,736_ parameters). We can speed this up by providing reasonable initial values for each component of the embedding:

1. If each vertex contains a stone that belongs to the current player.
2. If each vertex contains a stone that belongs to the opponent.
3. If each vertex does not contain a stone.

These components are the same as in the `baseline` branch, but the optimizer can unlearn them if they are not useful. The remaining features are initialized to a random value from the [gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution). An alternative would be to set the remaining elements to zero but that raises issues when it comes to learning rate.

## Liberty Count

The number of liberties is a very important feature to humans playing the game. So it would make sense to include it, whether it should be an embedding is questionable but lets try it:

1. If the current player is black.
2. If the current player is white.
3. Embedding of the 3×3 pattern for each vertex.
4. Embedding of the liberty count for each vertex that belongs to the current player (capped to 8).
5. Embedding of the liberty count for each vertex that belongs to the opponent (capped to 8).

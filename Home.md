| Network Name | Value (%) | Value Loss | Policy (%) | Policy Loss | L2 Loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| `dream-go` | 64.11% | 0.86 | 59.52% | 1.41 | 558.3 |
| `baseline` `e1f83e` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p16` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p32` `5a6659` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p32l08` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p32l16` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |
| `p64` | 00.00% | 0.00 | 00.00% | 0.00 | 000.0 |

Each measurement is taken from the last step using a smoothing coefficient of _0.9_, and batch size of _256_.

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

## Liberty Count

The number of liberties is a very important feature to humans playing the game. So it would make sense to include it, whether it should be an embedding is questionable but lets try it:

1. If the current player is black.
2. If the current player is white.
3. Embedding of the 3×3 pattern for each vertex.
4. Embedding of the liberty count for each vertex that belongs to the current player (capped to 8).
5. Embedding of the liberty count for each vertex that belongs to the opponent (capped to 8).

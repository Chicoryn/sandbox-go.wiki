If we want to perform rollouts we need a fast network that we can use to determine each move. We need to perform about 1,600 rollouts per 0.1 seconds, this means that if we allow for up to 722 moves per game each evaluation must take at most 0.0000000866 seconds, or 11,552,000 evaluations per seconds.

```
1600 / 0.1 * 722 = 11,552,000
```

A `i7-7900X` can do about 63.456 GFlops (single threaded) under ideal conditions, this means that each network can do at most 5,493 floating point operations if we wish to achieve the stated rollout throughput. An `i7-7820HK` can do about the same when using all threads, so this is a pretty good baseline:

```
⌊63,456,000,000 / 11,552,000⌋ = 5,493
```

Matrix multiplication is `O(p m (m + 1))`, where `m` is the number of input units, and `p` is the number of embeddings for each pattern. If we were to use the full number of input units, then we need a minimum of `1 · 361 · 362 = 130,682` floating point units. This is way out of bounds, but we can split the board into several sub-board (tiles) and evaluate each of them individually. This will be less exact but its a rollout function anyway so that is fine.

The cost of computing a single tile is `O(p t² (t² + 1))`, where `t` is the width and height of a tile. This gives us a total cost of `O(⌈19 / t⌉² · p t² (t² + 1))`.

```
O(⌈19 / t⌉² · p t² (t² + 1)) = 5493
=> m < 3.44421
```

This gives us a total of `⌈19 / t⌉² = 49` tiles with a one element embedding. We can also go slightly over budget by setting `p = 2`, giving us a total cost of 8,820 or 1,600 rollouts per 0.16 seconds. This is probably fine since weaker processors are probably paired with weaker GPUs anyway, and the program will probably bottleneck there.

## Network Architecture

The input features `I` is a `3×3×2` matrix where each slice `I[i,j,:]` is an embedding of the the 3×3 pattern around each vertex.

1. The board is split into 49 3×3 tiles, where the middle tiles overlapping, resulting in `T` with the shape `49×3×3×2`.
2. The tensor `T` is flattened to shape `49×18`
3. A feed-forward layer whose weights has shape `18×10`, resulting in `O` with the shape `49×10`
4. Each tile from `O` is re-positioned on the board and with the last `pass` element being minimum of all tiles. Any duplicate tile elements are averaged.
5. The entire full board is normalized (using a softmax) to determine the probability that each move should be played.

## Experimental results

A completely random policy would give an accuracy of about _2.8e-3_. I would not expect such a tiny network to give a much better result, but the embedding by itself should provide a fairly large boost.

The trained policy has about a 7.0% accuracy, a top 3 accuracy of 16.7%, and a top 5 accuracy of 23.7%, this is pretty good considering the size of the network and should be enough for a playout network whose main purpose is determining what stones are dead and alive:

![Tensorboard](https://i.imgur.com/TmLVxF2.png)
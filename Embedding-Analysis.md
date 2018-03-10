# Embedding Analysis

This is an analysis of the clusters that can be observed from the embeddings a 3×3 pattern centered on each vertex. A total of seven clearly distinct clusters can be identified using the t-SNE utility that is built in to Tensorboard.

Of the seven total cluster the first two are by far the largest, covering more than 50% of the point that seems to be part of a cluster. The remaining five clusters and small, and then there are a bunch of just random vectors spread out all of the place, maybe patterns without sufficient data to converge with another group.

## Cluster 1: Connectivity (19299)

This cluster seems to contain _connected_ shapes of either color, the centre point can be either filled or not but it always connects two groups to each other is a way that cannot be cut (with some rare exceptions depends on the stones outside of the pattern). This cluster is by far the largest (about 33% of all points) and pretty spread out, so there might be some degree of strength associated with each connection here.

### Examples

```
  X  Player   O  Opponent

X O O |   X X |     X | - - - | O   O | X X O |   X   |      
O O   |   O X |     X |       | O X O | X X X | X   X | X O O
O     | X   X | X   X | X X X |   O   |     O |       | O O O
```

## Cluster 2: Validity (14997)

This cluster seems to contain valid moves. All observed patterns has an empty spot in the middle and none of them would result in a self-atari.

The shape of the group is pretty spread, but clearly distinct from any other cluster, so I would expect that one could maybe find categories of valid moves within this group.

### Examples

```
  X  Player   O  Opponent

  X   | O   O | X X X |       | X X X | -     | O   O | X O  
O     |       | O   O |     X | O   O | -     | O     |      
- - - |   X X |   O X | O   X | X X O | -     | X O X |   O X
```

## Cluster 3: Cutting stone (18280)

This groups seems to be centered on cutting stones, i.e. groups of stones that separate another group into two, or in other words prevents two of the opponents groups from connecting.

### Examples

```
  X  Player   O  Opponent

O O X | O O X |   X O | O X   | X X O |   X O | - X X | X X   | 
  O X |   X O |   O X | X O X | O O   | O O X | - O O | O X O | 
  X O | O   O | O O X | O O X | X   O |   X X | - X O | O O X | 
```

## Cluster 4: ? (19694)

I am not quite sure what this cluster represents.

### Examples

```
  X  Player   O  Opponent

O   O |   X X | O O X | X X O | O O   | O O O | X O X | O X O | 
X     |   O   | X X   | X     |   X   | O X   | X O   |   X   | 
- - - | O X O | O O X |     X | X X O | X O X |   X O | X O X | 
```

## Cluster 5: ? (2594)

I am not quite sure what this cluster represents.

### Examples

```
  X  Player   O  Opponent

    O |     X |   O X | X   O | X     |   O   | X X O |       | 
X O X | X   O | X O X | X O X | X X O | O X   | X O   | O X   | 
X X   | X X   | O     | X O O | - - - | - - - |   O X |   O   | 
```

## Cluster 6: Borders (14570)

This cluster seems to represents territory borders, with some variety in how finished those borders are.

### Examples

```
131046:
X X - |   O   | O     | X O - | O X   | - - - |   O O | X O O
O O - |   O   |   X X |   X - |   X   |   X O | O O O |   O  
- - - | - - - | O   X | - - - |   O O |   O O | X X X |   X X
```

## Cluster 7: Peeps

This cluster seems to represents various variations of peeps, probes, or dead cutting stones, i.e. aji.

### Examples

```
  X  Player   O  Opponent

  X O | X O X |   X X |     X | X O O | X   X | O O X | O O   | 
X O X | O O O | O O X | O X X | X O X |   X   | X O   | O X O | 
      | X   X | X   O |     O | X   O | O     |     X |   X   | 
```
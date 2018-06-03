### Single-legal-move extension (--auto-extend=1)
Nodes (or chains of nodes) that have only one-legal-move are game theoretically completely linked. For example: Node A -> only one legal move -> Node B -> only one legal move -> Node C -> Many legal moves. Here A, B and C while different nodes are actually one game state, as from A you will inevitably land in C. They should have identical evaluations. Currently MCTS first vists A, propagates the score, then maybe visits B propagates the score and only on the third visit reaches C - while actually it could have directly  visited C and backed up that score to B and A. Not only would this save visits, but it is also probable that a deeper NN eval is more accurate then a shallow one (Beware: this is not always the case!). I called this auto-extending, because if only one legal move, we really want to first eval C and then just back up the score.

In chess these situations most often occur after a check, where the opponents King has only one move. In other games like Othello or Checkers there are even more prevalent. One example Position with Leelas normal MCTS:

```
position fen 5k2/6pp/p1qN4/1p1p4/3P4/2PKP2Q/PP3r2/3R4 b - - 0 1
go nodes 30000
.
.
info depth 2 seldepth 28 time 5179 nodes 19476 score cp -3 hashfull 40 nps 3760 pv c6d6 h3c8 f8f7 c8b7 f7g8 d1g1 f2f7 b7a8 f7f8 a8b7 f8f7 b7a8 f7f8 a8b7 f8f7
info depth 2 seldepth 28 time 5192 nodes 20254 score cp 9003 hashfull 40 nps 3901 pv c6c4 d6c4 b5c4
```

It takes normal MCTS 20254 nodes to find the correct move Qc4. 

With auto-extending (--auto-extend=1) it takes only 10340 nodes and time went down from 5192 to 2923ms:

```
info depth 2 seldepth 27 time 2919 nodes 10215 score cp 1 hashfull 23 nps 3499 pv c6d6 h3c8 f8f7 c8b7 f7g8 d1g1 f2f7 b7a8 f7f8 a8b7 f8f7 b7a8 f7f8 a8b7 f8f7
info depth 2 seldepth 27 time 2923 nodes 10340 score cp 7304 hashfull 23 nps 3537 pv c6c4 d6c4 b5c4
```
Well, one example does of not prove much, so i played a 10.000 game self-play match. I did not expect this change to be measurable, because even in chess such only-move cases are rare and even if they occur it was not clear if they really matter. The result was within those expectations - and probably 100.000 games are necessary to finally get out of the noise levels.

```
lc0-cudnn selfplay --parallelism=8 --backend=multiplexing "--backend-opts=cudnn(threads=2)" --games=10000 --visits=100 --temperature=1 --tempdecay-moves=10 player1: --certainty-prop=0 --auto-extend=1 --backpropagate-mode=0 --optimal-select=0 player2: --auto-extend=0 --certainty-prop=0 --optimal-select=0 --backpropagate-mode=0

tournamentstatus final P1: +2974 -2925 =4101 Win: 50.24% Elo:  1.70 LOS: 73.82% P1-W: +1705 -1267 =2028 P1-B: +1269 -1658 =2073
```

### Certainty propagation (--certainty-prop=1)
This is known in literature as MCTS-Solver or Proof-Number-Search. If we reach terminal (which are "certain") nodes, we can propagate the "certain" results from these nodes efficiently up the search-tree. Standard leela MCTS treats these "certain" results just like normal evaluations by the NN and does not use this information to prune branches. For example if one side can play a move thats leads to a terminal win node, we can make the parent node a "certain" win. Further, nodes whose children are all certain, become certain themselves with the max q among the certain childs being propagated up the tree. With this even MCTS can solve some shallow mates, and steer exploring the tree more efficiently and avoid branches that are "proven" to no longer need exploration. During move selection i always select decisive moves and always (try) to avoid anti-decisive moves (see Teytaud). Another nice property is that if we have a certain win at root we can play it immediatly, regardless of the visits that move received. 

One example position where current leela needs 446439 nodes to find the key move Qf8+: 
```
position fen 7k/pp4np/2p3p1/3pN1q1/3P4/Q7/1r3rPP/2R2RK1 w - - 0 1
go nodes 500000
.
.
info depth 2 seldepth 22 time 11827 nodes 409237 score cp 0 certain 0 hashfull 14 nps 34601 pv f1f2 g5c1 f2f1 b2g2 g1g2 c1a3 e5f7 h8g8 f7h6 g8h8 h6f7 h8g8 f7h6 g8h8 h6f7
info depth 2 seldepth 22 time 12265 nodes 445439 score cp 11730 certain 0 hashfull 14 nps 36317 pv a3f8 f2f8 f1f8
```

With certainty propagation Leela finds Qf8 in 223093 nodes:
```
info depth 2 seldepth 22 time 7526 nodes 198820 score cp 0 certain 76 hashfull 14 nps 26417 pv f1f2 g5c1 f2f1 b2g2 g1g2 c1a3 e5f7 h8g8 f7h6 g8h8 h6f7 h8g8 f7h6 g8h8 h6f7
info depth 2 seldepth 22 time 8300 nodes 223093 score cp 12800 certain 88 hashfull 14 nps 26878 pv a3f8 f2f8 f1f8
```
Again the general effect is probably small and hard to measure as proof-search needs high amount of visited nodes to be really effective. It should scale well with more nodes searched, but in order to generate 10000 games I had to limit search to 100 visits.
```
lc0-cudnn selfplay --parallelism=8 --backend=multiplexing "--backend-opts=cudnn(threads=2)" --games=10000 --visits=100 --temperature=1 --tempdecay-moves=10 player1: --certainty-prop=1 --auto-extend=0 --backpropagate-mode=0 --optimal-select=0 player2: --auto-extend=0 --certainty-prop=0 --optimal-select=0 --backpropagate-mode=0
tournamentstatus final P1: +2937 -2849 =4214 Win: 50.44% Elo:  3.06 LOS: 87.63% P1-W: +1718 -1140 =2142 P1-B: +1219 -1709 =2072
```

### Power-Decay-Averaging Tree Search (--backpropagate-gamma=0.75)
This is a variation on MA (Gudmundsson and Björnsson 2011) and partly of TO-MAST strategies (see Finnsson and Bjornsson 2008). While TO-MAST mainly uses MA for policy choices, Gudmundsson and Björnsson apply them to the propagation of Q. Instead of fixed weighting (corresponding to a percentage of visits) as in the aforementioned, i use a decay-power function that adapts to visit counts. MCTS in its Leela flavour often takes very long to revise initial optimistic (or pessimistic) evaluations that draw visits to suboptimal parts of the tree. To make lc0 update of q more adaptive and have less "memory" it can be restated as:
```
q_ += (v - q_) / (std::powf(n_, gamma) + 1);
n_++;
```
with sensible values for gamma between 0.5 and 1.0 (1.0 is normal Leela MCTS). I just picked 0.75 and got these results:
```
tournamentstatus final P1: +3138 -2431 =4431 Win: 53.54% Elo: 24.60 LOS: 100.00% P1-W: +1805 -1143 =2052 P1-B: +1333 -1288 =2379
```
This is quite promising. Its plays stronger, its simpler (one could get rid of w altogether making the node memory footprint smaller), numerically it can not overflow (unlike w) and its completely game agnostic. I hope somebody tries this in the go client (or has already tried something similar) and reports their results and conclusions.

One examplary position is solved by standard leela mcts in 41396 visited nodes:
```
position fen r4rk1/1bR1bppp/4pn2/1p2N3/1P6/P3P3/4BPPP/3R2K1 b - - 0 1
go nodes 50000
.
.
info depth 2 seldepth 35 time 28233 nodes 40825 score cp 0 certain 0 hashfull 233 nps 1446 pv b7e4 c7e7 f6d5 e7d7 d5c3 d1e1 f7f6 f2f3 e4d5 e3e4 f6e5 e4d5 e6d5 e2d3 f8e8 d7b7 a8a3 d3b5 c3b5 b7b5 a3d3 b5b7 e5e4 f3e4 d5e4 b4b5 e4e3 b5b6 d3b3 g1f1 b3b2 e1e2 b2b1
info depth 2 seldepth 35 time 28435 nodes 41396 score cp 110 certain 0 hashfull 234 nps 1455 pv e7d6 d1d6 f6e8 d6b6 e8c7 b6b7 f8c8 e2f3 a8a3 g2g4 a3c3 e5c6 g8f8 c6a7 c8a8 g1g2 h7h6 h2h4 c7d5 a7b5 c3b3 b5d6 b3b4 b7f7 f8g8 f7d7 a8f8
```

While backpropagate-gamma=0.75 solves it in 26033 visited nodes:
``` 
info depth 2 seldepth 29 time 16916 nodes 25269 score cp 128 certain 0 hashfull 173 nps 1493 pv e7d6 d1d6 f6e8 d6b6 e8c7 b6b7 f8c8 g2g4 a8a3 e2f3 a3c3 g1g2 g8f8 h2h4 f7f6 e5c6 c7e8 c6d4 e8c7 d4b5 c7b5 b7b5 c3b3 b5b6 f8e7 b4b5
info depth 2 seldepth 30 time 17141 nodes 26033 score cp 127 certain 0 hashfull 175 nps 1518 pv e7d6 d1d6 f6e8 d6b6 e8c7 b6b7 f8c8 g2g4 a8b8 b7a7 b8a8 a7b7 a8a3 e2f3 a3c3 g1g2 g8f8 h2h4 f7f6 e5c6 c7e8 c6d4 e8c7 d4b5 c7b5 b7b5 c3b3 b5b6 f8e7 b4b5
```
### Optimal-Selection (--optimal-select=1)
This is not yet final - and just a playground for various selection strategies, currently it does well at tactics (170/200 WAC Silvertestsuite) but suffers somewhat in selfplay, even though results against different opponents (non leela) are better. Needs more work. Might be useful for long analysis as it restores MCTS convergence properties (under some circumstances leela would never find moves no matter how many nodes visited.) Not recommended at the moment.


Note: all tests done with NN 5d46d9c438a6901e7cd8ebfde15ec00117119cabfcd528d4ce5f568243ded5ee
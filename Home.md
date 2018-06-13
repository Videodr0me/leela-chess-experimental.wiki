### Certainty Propagation and Autoextending 

more here:
https://github.com/Videodr0me/leela-chess-experimental/wiki/MCTS-Solver---Certainty-Propagation-and-Autoextending


### Moving-Average-Q (--backpropagate-gamma=0.75)
This is a variation on MA (Gudmundsson and Björnsson 2011), BRUE(alpha) by Feldman and Domshlak, and partly of TO-MAST strategies (see Finnsson and Bjornsson 2008). While TO-MAST mainly uses MA for policy choices, Gudmundsson and Björnsson as well as Feldman and Domshlak apply them to the propagation of Q. MCTS in its Leela flavour often takes very long to revise initial optimistic (or pessimistic) evaluations that draw visits to suboptimal parts of the tree. The main idea is to make lc0 update of q more adaptive and have less "memory". I tried:

**A decay-power function**
```
q_ += (v - q_) / (std::powf(n_, gamma) + 1);
n_++;
```
Gamma=0.75 yielded these results at 10000 games with 100 visits per move:
```
tournamentstatus final P1: +3138 -2431 =4431 Win: 53.54% Elo: 24.60 LOS: 100.00% P1-W: +1805 -1143 =2052 P1-B: +1333 -1288 =2379
```
but these results at 1000 games with 800 visits per move:
```
tournamentstatus final P1: +180 -193 =627 Win: 49.35% Elo: -4.52 LOS: 25.04% P1-W: +95 -102 =303 P1-B: +85 -91 =324
```
results for Gamma 0.955 at 800 visits per move are even worse:
```
tournamentstatus final P1: +182 -218 =600 Win: 48.20% Elo: -12.51 LOS:  3.59% P1-W: +104 -111 =285 P1-B: +78 -107 =315
```
I also tried a linear formula.
**Linear decay function**
```
q_ += (v - q_) / ((float)n_ * Beta) + 1);
n_++;
```
results for Beta=0.49 at 100 visits per move in 10000 games:
```
tournamentstatus final P1: +3775 -2486 =3739 Win: 56.45% Elo: 45.04 LOS: 100.00% P1-W: +1954 -1046 =2000 P1-B: +1821 -1440 =1739
```

results for Beta=0.49 at 800 visits per move in 1000 games: 
```
tournamentstatus final P1: +210 -198 =592 Win: 50.60% Elo:  4.17 LOS: 72.38% P1-W: +122 -98 =280 P1-B: +88 -100 =312
```
10000 visits, 500 games:
```
tournamentstatus final P1: +39 -55 =406 Win: 48.40% Elo: -11.12 LOS:  4.94% P1-W: +31 -15 =203 P1-B: +8 -40 =203
````
Puzzling that both schemes do so well at 100 visits, but get relatively worse at larger visit searches. Static approaches like BRUE(alpha) also did not really make a difference.  My current speculation on the reasons for working well on overall low visit searches and not on large visit searches (even though the large visit search tree should have many nodes near the leaves with low visits) is: There is an initial bias that is somehow correlated to the order of node visits and/or depth. It also might stem from a mismatch of the exploration and evaluation terms. There is something here that is worth studying, but its need more serious analytical work. I will revisit later.

### Optimal-Selection (--optimal-select=1)
This is not yet final - and just a playground for various selection strategies, currently it does well at tactics (170/200 WAC Silvertestsuite) but suffers somewhat in selfplay, even though results against different opponents (non leela) are better. Needs more work. Might be useful for long analysis as it restores MCTS convergence properties (under some circumstances leela would never find moves no matter how many nodes visited.) Not recommended at the moment.


Note: Test parameters were old default cpuct=1.2, fpu-reduction=0.0, and NN 5d46d9c438a6901e7cd8ebfde15ec00117119cabfcd528d4ce5f568243ded5ee

For test positions threads=1 and batchsize=1 were used for reproducability.

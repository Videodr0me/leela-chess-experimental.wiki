Often the value head is flip-flopping in capture sequences or sacrificial lines. In these cases a node might not get another visit for a long time (q to low) even though the next visit would overturn the previous assessment. If a sufficently larger NN absorbs all tactics this would probably cease to be an issue, but it is unclear if this is a realistic perspective. Also, such a large NN that absorbs all tactics would beg the question: Why search at all?

In the meantime i tried some simple mods to adress this. Basically parent_q is used not only for 0 visit nodes when deciding which node to expand, but also for nodes with more visits. This can be termed a "prior" or simply as "averaging" between parent q and succint values backpropagated from the node in question:


 
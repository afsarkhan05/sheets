### Bubble sort: 
biggest goes to the right. Each pass pushes the largest unsorted item to the end. After pass 1 the last spot is final, after pass 2 the second-last is final, and so on.

### Selection sort: 
smallest goes to the left. Each round scans the rest of the list, finds the minimum, and swaps it into the next spot from the left. It makes very few swaps (at most one per round) but always does a full scan.

### Merge sort: 

split, then merge. One correction: you don't sort the halves separately. You keep splitting until every piece has just one item, and a single item is already sorted. All the real work happens in the merge step, where you compare the front items of two sorted pieces and take the smaller one each time.
Quick sort: pick a pivot, smaller to the left, bigger to the right. After one partition, the pivot is in its final spot. Then you repeat the same thing on the left part and the right part.


### Insertion sort: 
pick up the next item and slide it left into place, like sorting cards in your hand.

### One more way to remember the difference between the last two:

Merge sort does the easy split and the hard merge.
Quick sort does the hard split (the partition) and needs no merge at all.

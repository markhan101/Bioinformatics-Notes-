To fix our problem, where we need to find the original string we use a matrix. SO for example if we have 4 genomes and we want a 4-mer we will get a matrix of 4x4.

After we get the matrix we can easily deduce the main genome using the frequency of each nucleotide in each column.

>[!Important] **However the main issue is getting the matrix from which to deduce.**

### The Brute Force Approach

Lets say we have multiple strings. We want a k-mer.

We use a sliding window to find the closest possible matches for our main window. We could get different potential matches in different strings. So we could potentially get like 5 matches in second string, 4 matches in 3rd etc.

We make new sub-matrices using all possible combinations.

---
#### The Math
So if we have a t string with length $l$ and we need a $k-mer$ for 1 matrix,

our total possible $k-mers$ will be $n-k+1$
while our matrix will be $t . k$

Total locations per matrix $(n-k+1)^{t.k}$

In our cases $k<<n$ and $n << t$ .

The possible combinations of our matrix would be 

$(n-k) ^ {t.k}$

but since k is so insignificant we just do $n^t$.

The final time complexity for such an algorithm would be $(n^t . k.t)$

---

Lets say we get the matrix and now we want a scoring mechanism to filter out our genome.

Assuming we have a genome matrix, for each column our consensus score will be the sum of the least nucleotide in each column. If there are equal number we can choose either.

Once done the matrix with the least score is prioritised.

And a sample string from that is produced as a possible final result.






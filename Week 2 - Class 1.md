To look for the $ori$ and $ter$ we can use the frequency of Cytosine or Guanine in each segment  of the equally divided segments of the genome.


Theoretically all segments should have equal number of Cytosine, but that is not the case.

>[!important] Due to replication and lagging strand in the mechanism, reverse strands have more C and less G compared to the forward strands where there is less C and more G.


To normalize this pattern we apply G-C Frequency.

We get negative and positive bars in the graph where the x-axis represents Genome Position (MB) and y-axis G-C Freq(%). So if our graph moves from negative to positive we can fins the $ori$ and if it moves from positive to negative then we have found the $ter$.


>[!important] We use G-C Freq instead of A or T due to a significant difference of G and C.
>

>[!warning] We use G-C to remove any outliers and normalize, otherwise we could have just based our evaluations upon which, among C or G, is higher.


---

### Skew Diagram

This diagram help us tell the difference between the total occurrences of G and C in the first $i$ nucleotides.

#### Calculation
If *C* : 
$$
skew_{i+1} = skew_i - 1
$$
If *G* :

$$
skew_{i+1} = skew_i + 1
$$
if *A* or *T* :

$$
skew_{i+1} = skew_i
$$


>[!Activity] Draw a skew graph for the following string: "TATGCGAATCGGTCACAGTACGCCA"

Using the min skew (lowest point of the skew diagram) we can identify the $ori$.

---
### Frequent Word Problem with Mismatches

What happens is when we want to find a DNA A Box we may not find an exact copy of our $k-mer$. We may find however, a very close a similar $k-mer$ with a slight change or mismatch. Here we introduce a new solution. We can count the frequency but allow a certain number of mistakes.

Thus if we want to find AAA but are given $ATA$ or $TTA$ or $AAG$ allowing a one mismatch. we can pick any of these three or all of them.

>[!warning] Overlaps are allowed, so a good solution is to use the sliding window technique



A question can be formed of the sort:

- **Count(Text,Pattern,d)**

>[!Activity] Compute Count (AACAAGCTGATAAACATTTAAAGAG, AAAAA, 2).


***Answer:***

```python
def count(text, pattern, count):

	total = 0
		
	for i in range(len(text) - len(pattern) + 1):
	
		sub = text[i:i + len(pattern)]	
		m = len(text[i:i+len(pattern)])
		n = len(pattern)
		
		
		#Edit Distance giving us the distance for correction 
		dp = [[0] * (n + 1) for _ in range(m + 1)]
		
		for i in range(m + 1):
			dp[i][0] = i
		
		for j in range(n + 1):
			dp[0][j] = j
		
		  
		
		for i in range(1, m + 1):
			for j in range(1, n + 1):
				if sub[i - 1] == pattern[j - 1]:
					dp[i][j] = dp[i - 1][j - 1]
				else:
					dp[i][j] = 1 + min(dp[i][j - 1], dp[i - 1][j], dp[i - 1][j - 1])
		
		if dp[m][n] <= count:
			total += 1
	
	return total

print(count("AACAAGCTGATAAACATTTAAAGAG", "AAAAA", 2))

#Answer is 11
```

---


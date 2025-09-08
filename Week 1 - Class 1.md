3 Quizzes (10%)
5 Assignments (10%)

S1, S2 (15%), (15%)

Info

Project  (10%)
Final (40%)

BIOINFORMATICS ALGORITHMS

---
## Project 

- Comprise of biomedical, genetic, images data
- Read up on some papers
- Proposal for the project in 4th week
- Mid-Project Eval 7th week (Presentation)
- Project Submission (Final Week)


---

The main course would essentially consist of 
1. Genomics -> DNA Sequences
2. Transcriptomics -> Exoressions (Vectors)
3. Proteomics -> Proteins

---
## Intro to BioInformatics

Interpreting biological data using computational methods.

---
## Genome Replications: A Vital Cellular Process

In a gene 80% of the gene is same for the same species, while the rest 20% are unique leading to unique charecteristics.

We get a long string of genes like "ATGCGATAACGT...". 
Usually in problems like this we need to solve things like finding origin string (ori), but this sort of problem is not clearly defined. Biologist usually perform segment deletions which is slow and costly.

### DnaA Box

An A box is the relative area  around the subset of strings which can be called the ori on which DNA polymerase attaches.

Now the problem modifes to finding out a "hidden message". The problem we have is this message is not well defined and we have no idea what it constitutes.

### LeGrand's Approach to decoding

When LeGrand found lots of data, the most common pattern he gave the name "THE" with each letter corresponding to the symbol in the pattern.

With this approach we understand that we can use similar methodology to now more accuately understand what the hidden message might be.

### The Frequent Words Problems

A pattern is a k-mer so if we know a substring with 5 letters we call it  5-mer.


Now the problem has been well defined. We get a string of text. Our message to find is also available with its length. A simple sliding window solution can easily help us find the pattern needed.

### The Clump Finding Problem

Instead of focusing on a specific hidden messgage, we look at any k-mer that forms a clumo in the genome.


A k-mer forms an (L, t)-clump inside a string Genome if ther is an interval of length L with a subset ,t, being repeated.






# Working Group

## Data Cleaning
1. Download entire pfam list
2. Create EC word bins
3. Classify pfams according to EC word bins
The pfams that do not classify into a EC bin will be ignored.

## Actual Data Processing
0.5. Sanity check - total number of "ase"'s match EC classification
1. Pick genomes/metagenomes
* 5 complete, well-annotated, and covered genomes from each domain in a variety of environments
* 10 metagenomes
2. Download pfam and EC list from each
3. Create distribution for each genome of pfams to ECs and ECs
4. Basic statistics (KS test, Welch's T test) over linked distributions
5. Profit $$$

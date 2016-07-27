## June 15-30
### In Excel
1. Input data for Fort Campbell (23 participants), Fort Bragg (23 participants), and Fort Eustis (12 participants).
2. Developed the 5x5 Alpha Matrix (cells are unique alpha-numeric values) for measurement of ISDI funding priority.
3. Use VLOOKUP table to match responses to alpha matrix scores.
4. Calculate frequency of alpha scores for each service (71x25 frequency matrix) for each fort.
5. Use frequency matrix to create individual alpha matrices for Campbell, Bragg, Eustis.
6. Used forts' alpha matrix observed marginal cells to calculate expected cell frequencies.
7. Calculate chi-square statistic to determine whether interruptibility or replaceability is given a higher (more critical) score on average (i.e. if the distribution is roughly equal across the diagonal 50-50 or if more weight should be given to either factor).
8. Performed marginal homogeneity statistical analysis on Bragg, Campbell, Eustis, and combined overall matrix.

## July 1-15
### In Excel
1. Created combined (71x25) alpha matrix to get alpha score frequencies across all forts.
2. Calculated percentage of responses falling in high critical and low critical windows for each service.
3. Developed 5x5 Score Matrix where cells are numeric scores from 10-2.
4. Created combined score matrix (71x25) from combined alpha matrix, where all values in the alpha matrix are assigned a numeric score ranging from 2 (lowest criticality) to 10 (highest criticality.
5. Calculated the average score for each installation service by summing the ISS's row in score matrix and dividing by the count of respondents.
6. Filtered and compare percentage of critical responses to average scores (to see if averages are accurate).
7. Found 10 most critical services by percentage of critical responses.
8. Found 10 least critical services by percentage of non-critical responses.
9. Created static graphs of most and least critical services.

### In Python
1. Wrote script for to manipulate .csv data files and to calculate average scores among soldiers of similar ranks (_ranksgiving.ipynb). Uses counts that account for missing data (labeled 'NA'). Plots the averages in bar plot (where rank can be either ordered or unordered) that is colored according to criticality level of average score (red - high, orange - significant, yellow - relevant, green - low). Plots the averages in bubble chart where y-axis is soldier ranks by increasing level, x-axis is average score (2-10), and bubble size is the number of soldiers in each rank.
2. 
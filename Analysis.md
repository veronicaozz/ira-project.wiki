## Analysis of Installation Services

*Matrix Development:*
- Created 71x25 matrix of all 71 services and the number of occurrences for each of the 25 unique possible rating combinations (1A - 9E) in each service. This was done for all 3 forts, which were combined to create an ‘overall’ 71x25 matrix that combined each of the 71x25 fort matrices of aggregate service rating combinations. 

### Questions Driving Analysis:

**What is the service’s average score? (i.e. How does one service compare to another?)**

Assigned a ‘summed score’ to the 25 unique alpha-numeric values by summing the 2 ratings together for each response (i.e. 1A = 1,1 = 2, 9E = 5,5 = 10). From there, created a ‘total score’ 71x25 matrix where each value in the matrix was the number of occurrences of the given alpha-numeric value in a given service multiplied by the summed score. All values in Alpha Matrix are assigned a score from 2-10 based on the sum of the two questions' responses (i.e. 1,1 = 2 ... 5,5 = 10). (i.e. ISS1 had 7 ratings of 1,1. 7 occurrences of 1A * the summed score value of 2 = 14). This allowed for the calculation of average scores for each of the installation services – the summative total score divided by the number of responses (N = 58, typically). Average scores for services ranged from 2 (the most critical risk level) to 10 (the least critical risk level).

**What percent of respondents agree that a service is critical/non-critical?**

Calculated what percent of a service’s ratings fell within the critical level window (1A, 2A, 2B, 3B) and what percent fell within the low level window (7D, 8D, 8E, 9E). Color-coded from light to dark green for low level percentages and color-coded from light to dark red for critical level percentages – the higher the percentage of critical level responses / low level responses, the darker the color. 

- Allowed to us to see what the top 10 services with the highest agreement among respondents for critical level risk severity are.
- Allowed to us to see what the top 10 services with the highest agreement among respondents for low level risk severity are.
- Could see which services had polarized responses (high agreement for critical level and high agreement for low level).
- Observe that it’s more common to agree on high critical levels than low critical levels (top service for critical level risk = 73.68% agreement, for low level risk = 53.45% agreement).
- Assess whether the averages were an accurate representation of the agreement within the population (we were concerned that the reduction to a single number for assessing criticality could be an issue/misrepresent the data).

**What factors are driving or influencing a service’s ratings?**
Based on top 10 and bottom 10, can look at demographics/categories of the data to explain trends in service ratings. 
Without using R to create a model, we used Excel to do discrete analysis to find any variables (respondents’ demographics, type of installation, commands, etc.) that influenced the outcome of the risk severity level for services. With discrete analysis, we created hypotheses of what we thought would lead to bias within the responses – typically between groups that benefited from using the service more than others. Could only look at one variable at a time and examine the odds ratios/percentages.

Factors of interest: PQ (living on vs. off post, for services which have more benefit for those living on-base), Gender, Race (for EEO, since POC benefit from the service and non-POC do not), Rank, EO, Commands (MCOM, NETCOM, AMC), Installation Supported (FORSCOM, TRADOC, certain facilities may not be used on TRADOC, like MTCs).

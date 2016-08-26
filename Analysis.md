## Analysis of Criticality and Installation Services

### Questions Driving Analysis:

**What is the distribution of ratings for a particular service?**

Created 71x25 matrix of all 71 services and the number of occurrences for each of the 25 unique possible rating combinations (1A - 9E) in each service. This was done for all 3 forts, which were combined to create an ‘overall’ 71x25 matrix that combined each of the 71x25 fort matrices of aggregate service rating combinations. The distribution of ratings for a particular service could be found by looking at a specific row where the first element is the service's ID.

**What is the service’s average score? (i.e. How does one service compare to another?)**

Assigned a ‘score’ to the 25 unique alpha-numeric values with high scores meaning higher criticality level (1A = 1,1 = 10, 9E = 5,5 = 2). From there, created a ‘total score’ 71x25 matrix where each value in the matrix was the number of occurrences of the given alpha-numeric value in a given service multiplied by the score. (i.e. ISS1 had 7 ratings of 1,1. 7 occurrences of 1A * the score value of 10 = 70). This allowed for the calculation of average scores for each of the installation services – the aggregate total score divided by the number of responses (N = 58, in the case that all respondents provided ratings for the service). Average scores for services ranged from 2 (the least critical risk level) to 10 (the most critical risk level).

**What percent of respondents agree that a service is critical/non-critical?**

Calculated what percent of a service’s ratings fell within the critical level window (top-left corner: 1A, 2A, 2B, 3B) and what percent fell within the low level window (bottom-right corner: 7D, 8D, 8E, 9E). Color-coded from light to dark green for low level percentages and color-coded from light to dark red for critical level percentages – the higher the percentage of critical level responses / low level responses, the darker the color. Provided: % of respondents who rated the service as high criticality, % respondents who rated the service low criticality, % respondents who rated the service neither as high nor low criticality.

- Allowed to us to see what the top 10 (most critical) services with the highest agreement among respondents for critical level risk severity are, by filtering w.r.t. highest percentage.
- Allowed to us to see what the bottom 10 (least critical) services with the highest agreement among respondents for low level risk severity are, by filtering w.r.t. highest percentage.
- Could see which services had polarized responses (high agreement for critical level and high agreement for low level).
- Observe that it’s more common to agree on high critical levels than low critical levels (top service for critical level risk = 73.68% agreement, for low level risk = 53.45% agreement).
- Assess whether the averages were an accurate representation of the agreement within the population (we were concerned that the reduction to a single number for assessing criticality could be an issue/misrepresent the data).

**What factors are driving or influencing a service’s ratings?**
Based on top (most critical) 10 and bottom (least critical) 10, we were able to look at demographics/categories of the data to explain trends in service ratings. Without using R to create a model, we used Excel to do discrete analysis to find any variables (respondents’ demographics, type of installation, commands, etc.) that influenced the outcome of the risk severity level for services. With discrete analysis, we created hypotheses of what we thought would lead to bias within the responses – typically between groups that benefited from using the service more than others. Could only look at one variable at a time and examine the odds ratios/percentages.

Factors of interest: PQ (living on vs. off post, for services which have more benefit for those living on-base), Gender, Race (for EEO, since POC benefit from the service and non-POC do not), Rank, EO, Commands (MCOM, NETCOM, AMC), Installation Supported (FORSCOM, TRADOC, certain facilities may not be used on TRADOC, like MTCs).

### Analysis of Participants’ Responses
Look at distribution of rating responses for each respondent for each fort.
- What percent of responses fall within each of the four risk severity levels?
- What percent of responses are the same (i.e. 1,1) across all installation services?
- What the average score for ratings is for each respondent? (Using ‘summed scores’)
List the most important and functional / important but broken / least important services in written commentary from each respondent’s survey. 
- Use as support for non-funded services.
- Create frequency graph for which services are mentioned in any of the categories.

-- Not all aspects of analysis are available on this page. App includes funding and level of impact to readiness analysis separate from topics discussed above. --
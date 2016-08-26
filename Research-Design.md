## Methodology
### Questionnaire Data (Level of Impact to Readiness Analysis)

Data collected upon traveling to four fort locations to collect data from U.S. Army senior leaders on how various installation services impact and enable unit readiness. Visited Fort Bragg (127th Engineer Battalion), Fort Eustis (597th Transportation BDE), Fort Campbell (1-187 Infantry Battalion), and Fort Hood (2nd Armored Brigade Combat Team & 3rd Cavalry Regiment). At each location, enlisted and non-enlisted officers were gathered in a classroom setting before introducing a survey.

Data was acquired by means of a comprehensive survey that listed seventy-one individual Installation Service Standards (ISS) and required participating Army senior leaders to answer two questions on a 5-point scale. ISSs were ranked based on the two criteria: Q1 Interruptibility, which indicated how long an installation service could be interrupted without adverse readiness impacts, and Q2 Replaceability, which indicated how difficult it would be to replace or replicate an installation service with another provider from any source. Demographic and unit-specific information about respondents was recorded via survey response, including rank, race, gender, age, number of dependents, housing location, MOS, current staff position, and time in current position. A blank version of the first page of the survey can be found in the appendix (1.1).

Interruptibility and replaceability given equal initial weight in determining the overall rank of the service. To minimize subjectivity in scoring and the resulting impact to the data quality, each survey was prefaced with a cover sheet detailing the meanings of the 5-point scale with relation both to interruptibility and replaceability (Appendix 1.2). ISS rankings were assessed based on the Installation Service Dependency Index (ISDI), which categorizes four levels of funding priority. 

### Score Assignment

Ratings for interruptibility and and replaceability were assigned to two matrices: a 5x5 alphanumeric matrix with unique alpha-numeric values in each of the cells (Appendix 1.3), and a 5x5 criticality score matrix whose values ranged from 2 (a score of 5,5 -- the lowest possible criticality rating for a service) to 10 (a score of 1,1 -- the highest possible criticality rating for a service) (Appendix 1.4). 

We primarily used the alphanumeric matrix throughout our Excel work and the criticality score matrix when manipulating data either in R or Python. Both matrices have identical color-coding, ranging from red in top-left (high criticality) to orange (medium-high criticality) to yellow (medium-low criticality) to green in bottom-right (low criticality).

> **Q:** Why use alpha-numeric values instead of numbers?

> **A:** An alpha matrix was used to assign each respondent’s score to a unique alphanumeric value; while using a summation of scores (i.e. 2 when the response is 1,1) has been employed historically, we approached the analysis with the goal to conserve as much information as possible instead of condensing responses at an early stage. It’s always possible to, from there, condense to a 9x1 (summation scoring) matrix or 4x1 matrix (critical levels) for readability in proportions. Allows us to combine on multiple levels (respondent, fort, total – 3 separate levels of matrices).

> Using alphanumeric values allow us to calculate the true weights of interruptibility and replaceability by comparing across the matrix’s principal diagonal. Additionally, we are able to assign criticality effectively to the most extreme responses, i.e. high criticality to values in the top-left corner (1,1 – 2,2 scores) and non-criticality to those in the bottom-right corner (4,4 – 5,5 scores). 

> We believe this alpha matrix gives a fair distribution of the risk severity levels, with critical and low levels having the same number of values (4) and any response with a response of 1 retaining at least a significant level of risk severity.

In the R Shiny application, however, the alpha matrix used was condensed, or rather, converted to a score matrix ranging from 2 (lowest impact on readiness) to 10 (highest impact on readiness) for all responses. Interruptibility and replaceability were given equal weight in determining impact on readiness. The aforementioned scores were averaged across all 119 respondents to provide an overall ranking for the seventy-one ISSs and to determine each service's level of impact on readiness. While the alpha-numeric values allowed for better understanding of the distribution of responses, it was decided that the values may be confusing if not converted to a numeric scale to calculate averages.

Ranges for the four levels of impact to readiness (high, moderately high, moderate, low) were calculated by breaking up the overall range of averages (from minimum score to maximum score) into four equal quadrants. Analysis of services was conducted primarily on services with high level of impact to readiness and low level of impact to readiness to identify  both critical, under-funded services and non-critical, over-funded services.

#### Assumptions Made:
*With regards to collected survey data.*
- U.S. Army unit leader interviews are representative of intent.
- Assuming supportive participation and usage of scoring guidelines with data call.
- Data collection from unit leader interviews will be completed within the necessary timeline to inform development of Courses of Action (COAs)/recommendations.
- Sufficient cross-walk can be conducted to establish a linked hierarchy of ISS-Reporting Organization Code (ROC)-Army Program Element (APE)-Military Decision Package (MDEP).

#### Limitations:
*With regards to collected survey data.*
- Quality of data received from organizations.
- Not all questions were answered.
- Possibility for bias within responses.
- Collected at specific times and locations (possibility for misrepresentation of optempo and other locations).

### ePROBE Financial Data (Funding Analysis)
Financial data was obtained from the Army PROBE database for fiscal years 2010 through 2021. In creating a unique ID for every entry of financial data from the Installation Program Evaluation Group (II PEG), a crosswalk was established between Army Program Elements (APE) in the II PEG and their corresponding ISS; this enabled linkages to past and future requirements/funding for 65 of the 71 ISS. The full crosswalk is available for download through the app under the 'Methodology' tab.

ISSs 903-906, 803, and 308 could not be matched to APE financial data. The 16 services with shared APEs (102-105, 115-116, 118, 253-254, 300, 302, 309, 504, 512, 901-902) were analyzed conservatively by distributing requirements/funding across ISSs respectively.

The ePROBE data pull yielded service details (APE, Management Decision Package or MDEP, ISS) as well as both actual funding received by the service and the service's required funding; using Python, a script was developed to calculate a third column of information giving the funding delta, which is the difference between between actual funding received by ISSs (henceforth referred to as 'funding') and required funding (henceforth referred to as 'requirement'). A negative funding delta, or deficit, means that the service is under-funded while a positive funding delta means that the service was over-funded within that fiscal year. Funding deltas of value 0 indicate that the requirement was met.

Because not all funding and requirements were provided for ISSs, assumptions regarding the true funding delta were made in analysis using a table for six F/R (funding-requirement) scenarios. For example, in cases where funding is positive and the requirement is 0, the funding delta is assumed to be 0, or met. Each ISS's calculated funding, requirement, and delta data for each fiscal year is available for download through the app under the 'Raw Data' tab.
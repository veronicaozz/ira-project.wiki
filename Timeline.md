# Completed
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
Received Python 3.4 and R/Rstudio on July 8th.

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
10. Compiled all alpha data from Eustis, Campbell, and Bragg into one file. Replaced all alpha scores with numeric scores according to score matrix (1A = 10, ... , 9E = 2)
11. Created bubble charts based on average scores by rank.
12. Made predictions as to which services would be affected or biased by which demographic elements.
13. Tested demographic predictions by calculating frequency of critical/significant/relevant/low responses by levels of demographics (N) in individual (discrete) Nx4 matrices.
14. Created .csv files with data to feed R Shiny app (frequency of respondent scores).

### In Python
1. Wrote script for to manipulate .csv data files and to calculate average scores among soldiers of similar ranks (_ranksgiving.ipynb). Uses counts that account for missing data (labeled 'NA'). Plots the averages in bar plot (where rank can be either ordered or unordered) that is colored according to criticality level of average score (red - high, orange - significant, yellow - relevant, green - low). Plots the averages in bubble chart where y-axis is soldier ranks by increasing level, x-axis is average score (2-10), and bubble size is the number of soldiers in each rank.
2. Wrote script to manipulate .csv files and calculate average scores by gender (genderbender.ipynb). Plots the averages either as bar plot or bubble chart (same as above).
3. Wrote script that creates 'demographic generator' with a single parameter (the desired service number, ranging from 1-71) and creates multiple bubble charts for that single installation service by gender, # dependents, level of rank, fort, race, living on/off post (demographix.ipynb).

### In R/RStudio
1. Began working on R Shiny app (using primarily shiny, shinydashboard, plotly).
2. Watched [shiny tutorials](http://shiny.rstudio.com/tutorial/) and researched how to write ui/server files.
3. Created and manipulated practice R Shiny apps to understand how dynamic plots function based on user input.
4. Created shinydashboard with selected 'Font Awesome' icons and desired tabs.
5. Created frequency plot of the distribution of responses for installation services as a bar plot (not a histogram!) with drop-down menu to select the service.
6. Created buttons that displayed the percent of responses that were critical and non-critical for selected service.

## July 16-27

### In Excel
1. Received financial data from MAJ Boncich with the actual funding and required funding for the years 2010-2021 for all Army Program Elements (APEs) associated with any installation service.
2. Updated .csv file feeding R Shiny app for the 'Financial Deficits' dynamic graphics (issforcritlevels.csv).

### In Python
1. Wrote Python script to manipulate financial data and account for inconsistencies in the manual entry of actual and required funding for APEs (deficit_match.csv). Accounted for eight possible scenarios of data entry to determine true deficits between funding given and funding required (D = F-R). Script both read entry data and wrote a new .csv file containing the corrected deficits (corrected.csv)

### In R/RStudio
1. Created NavBar within 'Criticality Level' and 'Financial Deficits' pages for streamlined appearance.
2. Created bar plot of corrected financial data to illustrate individual service's financial deficit from 2010-2021. Color-coded 2010-2016 in blue (completed) and 2017-2021 in magenta (projected) in 'Financial Deficits' page.
3. Added buttons for total deficit from 2010-2016 (completed) and projected deficit in 2017-2021 (projected) to 'Financial Deficits' page.
4. Created multi-series line graph with aggregate deficits for years 2010-2021, which allows users to view multiple services simultaneously in the 'Financial Deficits' page. 

## July 27-August 5
### In RStudio/Python
1. Created co-referencing graphs for risk representation -- a small graph that allows users to see the timeline of a certain service's risk level over a 12-year period and a larger graph which allows users to see all services' risk levels for a given year.
2. Resolved issues with financial ePROBE data; there was some issue with the pivot tables, so we had to redo the process several times before getting the problem worked out (used pivot tables and VLOOKUP to wrangle the data).
3. Wrote script that returned deficit/requirement ratios for all installation services.
4. Formatted soldier commentary in new csv file and added in app section to view both Positive and Negative Commentary for any of the 71 installation services.
5. Completed Fort Hood data input (61 questionnaires).
6. Made modifications to script that returned the correct financial information for different lines of ePROBE data and updated all the csv input files to reflect the correct financials for all services.

## Aug 8-16:
### In RStudio/Python
1. Created 'Methodology' page with multiple download data options, information on both 'Readiness Impact' and 'Financials', and the matrices/scripts used to format the ePROBE data/questionnaire data.
2. Created 'Raw Data' page with dynamic dataframe to look at financial data (deficit-requirement ratios, deficits, funding, requirements) for all 71 services and filter by largest/smallest/specific interests.
3. Created 'Demographics' page with 2 dynamic plots; first, a plot that allows you to look at the average scoring of services across all four fort locations (and compare to the overall average) and second, a plot that allows you to explore any 1 of 7 demographic groups to gain insights on specific services (Rank, Living On/Off Post, Gender, Race, Age, Number of Dependents, Enlisted vs. Officers).
4. Worked on 'Key Insights' page, but did not have enough time to complete. Key insights would have shown: highest risk services (basically a zoomed-in version of the Risk Assessment plot), bar plots of deficits and deficit-requirement ratios for highest risk services, and bar plots of the under-funded services and over-funded services for each year (which will allow for a discussion of the reallocation of resources).
5. Created dynamic checkboxes and drop-down selection menus to filter services by Command (IMCOM, NETCOM, AMC), by Readiness Impact Level (High, Moderately High, Moderate, Low), and by custom choice (all).
6. Added features to 'Readiness Impact Levels/Individual': a commentary tabpanel to see both positive and negative comments from soldiers, a flexdashboard gauge plot that displays the average ISDI score for a service (color and bar are dynamic), a dynamic textbox that displays the service's description. Made changes to the distribution bar plot (to display 2-10 scores assigned to responses instead of 1,1-5,5 combinations of responses).
7. Added features to 'Financial Deficits/Individual': plot of Funding, Requirement, Delta for given service and given year, info-boxes that reflect how the service ranks against other services in that given year, bar plot of service's overall funding for fiscal years 2010-2021, bar plot of service's overall requirements for fiscal years 2010-2021.
8. Added 'Comparison of Funding and Requirements' page, which allows the user to see the rankings of services for a given year in a single plot for funding, requirements, and funding deltas. Annotation arrows allow for easy understanding of the year and where the service falls on the plot of all 71 services. 

## Aug 17:
### Presentation to CAA Leadership
#### Final Administrative Review Board (FARB) Presentation of the Installation Readiness Analysis (IRA) Project to the Technical Director of the Center for Army Analysis and affiliated company.

## Aug 23:
### Presentation to Sponsor at Pentagon
#### Presentation of Installation Readiness Analysis (IRA) Project to the Principal Deputy Assistant Secretary of the Army for Installations, Energy & Environment (DASA-IE&E) at the Pentagon.
### Deficit Calculation
Financial information had to be parsed line by line to account for differences in input. Each line of data had the ISS number (62 unique ID numbers), and both the given funding and required funding per year from 2010-2021 (a total of 12 fiscal years). As years 2017-2021 are currently a projection, the requirements for those years have not yet been completed, but funding has been administered for the 5-year period as of 2016. We determined three scenarios for funding services: under-funding (required funding exceeds actual funding), met-funding (required funding equals actual funding), and over-funding (actual funding exceeds required funding). 

However, as all financial data for services was entered manually, methods for illustrating a lack of funding varied across the board for different services. All in all, there were six possible funding-requirement combinations with eight outcomes: (0,0 = met), (0,+ = under-funded), (-,0 = under-funded), (-,+ = under-funded), (+,0 = met), (+,+ = either met, under-funded, or over-funded). A zero in the actual funding column could mean either met or under-funding; Osborn developed a Python code that would account for these cases and return the correct deficit information in a csv file. The code also separated fiscal year requirements, fiscal year funding, resulting deficits, deficit categories (over, under, met labeling), and deficit/requirement ratios.

### Formula for Risk
Risk = level of criticality + total amount of funding deficit (2010-2021). 

### Graphic Representation
Risk was deemed best understood through a bubble chart where the x-axis is the average critical level for the installation services and the y-axis is the total deficit in dollars. The number of years (or percent of the time) that a service was underfunded determined the size of each bubble (i.e. if a service was underfunded for 1 out of the 12 years, the size of the bubble would be 8.3% the size of a service with 12/12 years underfunded). This combines both the financial piece of the project (determining the level of funding and size of deficits for all installation services) with the survey input on the level of criticality each service has to overall mission readiness.

Originally, we wanted the y-axis to be the ratio of deficit to required funding, as this would allow us to see the deficit as a percentage and better understand the impact of lack of funding for individual services. For example, a deficit of $3 million has less of an impact for a service that requires (and typically receives) $100 million in funding compared to a service that requires (and receives) $5 million in funding. A y-axis of total deficit would not necessarily allow us to see this kind of impact and the largest deficits would unquestionably be tied to services which had already traditionally received hundreds of millions in funding.

However, with the differences in financial input particularly in the actual funding received columns, creating the ratio of deficit/requirement became problematic with zero-division errors and bias towards 1 (since the deficit = requirement or funding in several of the described cases).

## Ratios
Average Ratio of D/R PER APE:
An ISS ratio is the average deficit/requirement ratio for an installation service across all APEs for that service, per year (2010-2021). Means "On average across the APEs related to an installation service, the service is underfunded/overfunded by X% of its requirement."

Ratio of D/R PER SERVICE:
At the service level, ratio = sum(all deficits total over all APEs for that service)/sum(all requirements over all APEs for that service). Means "The service is underfunded/overfunded by X% of its requirement."
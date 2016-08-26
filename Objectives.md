## Purpose:
Provide ASA-IE&E with an analytical overview of the direct and indirect linkages between installation and service programs and the U.S. Army’s readiness posture, and show the potential impact of funding below requirements levels. The analysis will serve to assist future POM planning and funding.

## Objectives:

*With regards to service criticality:*
- Determine installation and service program linkages to Readiness.
- Develop a proposed prioritization matrix to help articulate the direct and indirect support to U.S. Army readiness.
- Develop methodology to measure the criticality of facilities on an installation.
- Transform qualitative commentary provided by respondents about most critical/least critical services into constructive quantitative data to be used as support for main insights.

*With regards to service funding:*
- Analyze the Installation Program Evaluation Group (II PEG) installation and service funding; comparing funding levels to requirements to assess short- and long-term impact of deferred funding on Army readiness.
- Perform CUFR analysis to determine Amy Program Elements (APEs) that are under-funded based on Headquarters Department of the Army (HQDA) critical requirements.

*End Goal:*

Ultimately, link service criticality level to service funding to develop insights on where to divest in low priority services and invest in critical services during future POM planning. This can be achieved through a comparison of II PEG funding/requirements to assess high/low priority installation services that support unit readiness which have been under-funded in the past.

### Programming Aspects:
1. Develop an effective and comprehensive R Shiny app to display data-related insights (in particular, funding/criticality comparisons) both for future reference and as a way to interact with the data with specific intent. Usage of R libraries *shiny, plotly, shinydashboard, ggplot2, rsconnect, scales, data.table, dplyr, flexdashboard*.
2. Use Python (*matplotlib, numpy, pandas*) to manipulate csv file and for data visualization -- to create both dynamic and static graphs for presentation.
3. Manage both financial and survey data in Excel to: 
    - compile survey results
    - clean data
    - create alphanumeric and score matrices by service, fort, and overall
    - analyze distribution of scoring across demographics
    - calculate criticality levels/criticality percentages/score averages for all services
    - analyze distribution of individual respondents' service ratings to correct for potential bias
    - create static graphs
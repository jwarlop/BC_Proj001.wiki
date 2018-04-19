# Project #1 UCSD Bootcamp
## Medicare Analysis
### Team Members
* [Noreen Malik](#noreen)
* [Rene Venema](#rene)
* [John Warlop](#john)
* [Alex Wooten](#alex)

[GitHub Repository](https://github.com/jwarlop/BC_Proj001)
### [Appendix](#appen)



<a name="noreen"></a>
# Noreen's Section
```diff
- For Noreen's work as project manager, follow links HANDOUT and PRESENTATION 
```
[PRESENTATION](https://github.com/jwarlop/BC_Proj001/blob/master/DataVizPresentation_PPT.pdf) | 
[HANDOUT](https://github.com/jwarlop/BC_Proj001/blob/master/hospital%20charge%20data%20handout%20PDF.pdf)
## Hypothesis(see links above)
  
## Sources(see links above)

## Assumptions(see links above)

## Analysis(see links above)

## Lessons Learned Deal with what you have. There will be no perfect data set. Adjust what you are able to and keep going. There will be road bumps along the way but know the general direction you are going

## Conclusions Project could not have been alone. Great team effort. Everyone did their piece to make the whole puzzle.

<a name="rene"></a>
# Rene's Section

## Hypothesis

There's a correlation between Average Covered Charges and Average Medicare Payments.
  
## Sources

* https://data.cms.gov/Medicare-Inpatient/Inpatient-Prospective-Payment-System-IPPS-Provider/97k6-zzx3
* https://en.wikipedia.org/wiki/List_of_geographic_centers_of_the_United_States
* https://www.census.gov/

## Assumptions

Majority of people who are entitled to Medicare are aged 65 and plus.

## Analysis

## Lessons Learned

Can be tough to find reliable data.
Ask for peer review:

* one of my plot shows absolute differences whereas it should've been relative differences
* one of my Top 5 data frames should've been sorted descending, not ascending.

Start with one main overall plot and try to zoom in using additional plots with subsets.

## Conclusions

There seems to be a correlation between Average Covered Charges and Average Medicare Payments.
Statistical calculations support this hypothesis.

<a name="john"></a>
# John's Section

## Hypothesis
   Tax filers with higher adjusted gross incomes pay more in out-of-pocket costs.
## Sources
* IRS - https://www.irs.gov/statistics/soi-tax-stats-individual-income-tax-statistics-2015-zip-code-data-soi
* HHS - https://dev.socrata.com/foundry/data.cms.gov/ehrv-m9r6
## Assumptions
* Out of pocket costs can be calculated from medicare data
* IRS data bins for agi(25K width) assumed all filers average agi was midpoint in range
   
## Analysis
   ![screenshot](https://github.com/jwarlop/BC_Proj001/blob/master/agi_vs_avg_oop.png)
## Lessons Learned
* The particular form of data that you are looking for is not readily available w/o cost.
* When data is found, it is not in the form in which you would like it.
* Using Jupyter Notebooks is problomatic when git is used.
## Conclusions
   Given the limited availability of medicare data which can be drilled down to showing the specificity of out of pocket costs.  The limited view I was able to gather -- typical out-of-pocket costs are $4500 dollars -- did show that out-of-pocket cost do not correlate with higher adjusted gross incomes.

<a name="alex"></a>
# Alex's Section
## Hypothesis
  I hypothesized that the population of an area would have no effect on provider out-of-pocket costs.
## Sources
Data.CMS.gov - https://data.cms.gov/Medicare-Inpatient/Inpatient-Prospective-Payment-System-IPPS-Provider/97k6-zzx3

Census data - https://www.census.gov/data/tables/2017/demo/popest/state-total.html
## Assumptions
To calculate out-of-pocket costs, I subtracted: average total payments - average medicare payments = out-of-pocket
## Analysis

## Lessons Learned
How to properly use Github in a group setting
How to clean data sets so that they are able to merge with other data sets and be compared
## Conclusions
I found that there does seem to be a slight correlation between state population and out-of-pocket costs.
<a name="appen"></a>
#Appendix(supporting material, external links, etc)





# Project #1 UCSD Bootcamp
## Medicare Analysis
### Team Members
* [Noreen Malik](#noreen)
* [Rene Venema](#rene)
* [John Warlop](#john)
* [Alex Wooten](#alex)
### [Appendix](#appen)

<a name="noreen"></a>
# Noreen's Section


## Hypothesis
  
## Sources

## Assumptions

## Analysis

## Lessons Learned Plan Plan Plan

## Conclusions

<a name="rene"></a>
# Rene's Section

## Hypothesis
  
## Sources

## Assumptions

## Analysis

## Lessons Learned

## Conclusions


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





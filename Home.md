# College Value Based On Starting Salary
## Team Members
* Daniel Lin  daniellin256@gmail.com  
* June Lee leejune@uw.edu  
* Matthew Putra matthewputra.mp@gmail.com  

## Affiliation
Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019   

## Problem Situation
The stakeholders of this problem situation are: students, colleges, and employers. Indirectly affected by skyrocketing tuitions are parents, who often bear the brunt of college costs. The setting of the problem is the United States in 2019. The values and tensions at play are the opportunities afforded by college and the costs of attending college. There is an element of prestige in attending a good college and earning a high income. Relevant ethics and policies around the issue include government support of education, greed in the educational industry, and student-lending practices.

## What is the problem?
In recent decades, the price of college has skyrocketed while the median income coming out of college has not experienced a dramatic increase. As such, the value of college, particularly the degrees being obtained, are facing scrutiny. In other words, the problem facing many Americans: is it worth it to attend college? If so, which colleges and which majors offer the best changes of financial success?

## Why does it matter?
The rising issue of expensive college tuition and student loans has affected millions–both in the short and long term–including ourselves. In this situation, it would be crucial to evaluate whether the investment we are making into education is actually "worth" its cost. By investigating whether the cost of college increases the "worthiness" of college, students are able to make better decisions about their education.

## How will it be addressed?
The problem will be addressed by analyzing the data set while providing the context of the overall issue and impact. The analysis compares the ratio between different college tuition and the starting salary of students from various colleges. The ratio will then be used to calculate the value of a college, demonstrating if better a “better” life–defined by financial status in this case–is guaranteed with the price of a college education.

## Research Question
1. How is the value of each college affected by the tuition and starting salary?
2. How is the value of a major affected by the starting salary?

## The Data Set
The original data set that we will use is called ["Where it Pays to Attend College"](https://www.kaggle.com/wsj/college-salaries?fbclid=IwAR3NM-_MjuOc5UWDC3R2Y64zUctnw_ZKV308GWUpbQgYlMoj8Y6KvY-94s0). The Wall Street Journal created the Kaggle page, but the original data set is also present on the Wall Street Journal website. It was originally created to demonstrate which college, region, major, and type of school "leads" to the highest starting salary.  
This file contains 3 data sets: the starting salary by degrees, by college, and by region. The data sets we are using are well organized and have high credibility. However, there are majors and schools that are excluded; desired values are chosen for a specific reason. There are also possibly hidden political realities in the choosing of these values, remaining a mystery.  
Our data, as mentioned, is very organized and clean. There were no missing values that we needed to deal with, but the data set did lack some information we needed. We will be using additional data sets to fill in other values we need (college tuition and income tax by state).
More information about these data sets can be found in *Appendix 1: Data Dictionary* below.
### Data Set 1: "Degrees that Pay Back"
* Each observation (50 majors) represents one major.
* Variables:
   + Undergraduate Major
   + Starting Median Salary
   + Mid-Career Median Salary
   + Percent change from Starting to Mid-Career Salary
   + Mid-Career 10th Percentile Salary
   + Mid-Career 25th Percentile Salary
   + Mid-Career 75th Percentile Salary
   + Mid-Career 90th Percentile Salary
* More specific or uncommon majors were excluded.
### Data Set 2: "Salaries by College Type"
* Each observation (269 schools) represents one school.
* Variables:
   + School Name
   + School Type
   + Starting Median Salary
   + Mid-Career Median Salary
   + Mid-Career 10th Percentile Salary
   + Mid-Career 25th Percentile Salary
   + Mid-Career 75th Percentile Salary
   + Mid-Career 90th Percentile Salary
* Not all colleges across the US have been included.

## Information Visualizations
Our main approach for visualizing the data sets is using maps. 
* The difference between the starting median salary, mid-career, and tuition will be visualized by using a bar graph after a college has been selected.
* The mid-career salaries will be displayed by each percentile through a bar graph along with the first bar graph. 
* The income tax of each state will be plotted depending on the starting salary of each school/major and the tax bracket (low income, middle income, high income, etc). This will help the users determine the most "efficient" place to work.
* The starting salary of each region will be plotted to visualize the starting salaries across the US.

## Shiny Application

## Conclusion

## References
[Main Data Set](https://www.kaggle.com/wsj/college-salaries)   
[Income Tax Data Set](https://taxfoundation.org/state-individual-income-tax-rates-brackets-2019/)
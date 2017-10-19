
### 10/19/17
### Lang Qin
### Metrics + Data Visualization I
### Prototype a time series interactive

## INTRODUCTION

In this assignment, I need to find some time-series or statistical data, think about the narrative that I will build around it, and write a pitch explaining the story and linking to the data.
Moreover, I need to defend my pitch in a few short arguments, describing the format of your data, and what tools/languages I will use to explore and visualize it.
Finally, I need to use the practice exercise to defend my pitch with a prototype.


## ANALYSIS

![Imgur](https://i.imgur.com/NIRM1A7.png)

[U.S. Crime Rate data](https://data.opendatasoft.com/explore/dataset/us-crime-rate@public/)

I found time-series data of the US crime rate from the FBI, which consist of numbers of criminal offenses by category, by year, and the rate is per 100,000 Inhabitants. 
The data range from 1998 to 2012, and they are classified into nine categories, which are Violent crime, Murder and nonnegligent manslaughter, Rape, Robbery, Aggravated assault, Property crime, Burglary, Larceny-theft, and Motor vehicle theft, every category contains the exact number of crimes and the rate. The overall population is also provided.

Firstly, I want to use the data to compare different crime rates, which will show that some relatively slight crimes like Larceny-theft, Property crime and Motor vehicle theft have larger numbers of cases, while some serious crimes like Murder and nonnegligent manslaughter, Rape and Robbery have lower numbers of cases. Rape has the least number of cases, but Aggravated assault and Violent crime also have relatively high numbers of cases, which should be an issue for the police.

Secondly, I want to tell a story about what kinds of factor influenced the crime rate. I noticed that coincidently, almost all kinds of crime had 2 sharp decreases in late 90's and after 2010. There were several theories analyzing the factors that contributed to the decrease in late 90's, including The number of police officers increased considerably in the 1990s. And On September 16, 1994, President Bill Clinton signed the Violent Crime Control and Law Enforcement Act into law. Under the act, over $30 billion in federal aid was spent over a six-year period to improve state and local law enforcement, prisons and crime prevention programs.

Other factors include rising income, legalized abortion, changing demographics of an aging population, etc.

I also noticed that for some certain crimes, they had an obvious rise around 2007-2008, like Robbery, Violent crime, Murder and nonnegligent manslaughter. And that was the very time when the financial crisis happened. I'd like to say that the economic climate is an important factor that influences the crime rate. According to the UNODC report Monitoring the Impact of Economic Crisis on Crime. During periods of economic stress, the incidence of robbery may double, and homicide and motor vehicle theft also increase, in particular during the global financial crisis of 2008.  In 8 of 11 countries undergoing economic upheavals, a link between economic factors and crime could be clearly established. Moreover, according to a news in 2009, Police chiefs in the United States say the economic downturn is fueling a rise in crime and warn that cuts to their budgets could handcuff their efforts to tackle it.

Hence, I want to use year as X-axis, and rate as Y-axis and overlap all the curves of different kinds of crime rate together to show their patterns, and use Html, CSS and Javascript to visualize it.

Here is the link of the prototype:

[Time series data files](https://github.com/LangQin0301/Time-series-data)

![Imgur](https://i.imgur.com/1Cgskvr.png)

## RESOURCES

* [U.S. recession fuels crime rise](https://www.reuters.com/article/us-usa-economy-crime/u-s-recession-fuels-crime-rise-police-chiefs-say-idUSTRE50Q6FR20090127)
* [Economic crises may trigger rise in crime](http://www.unodc.org/unodc/en/frontpage/2012/February/economic-crises-can-trigger-rise-in-crime.html)
* [U.S. Crime Rate](https://data.opendatasoft.com/explore/dataset/us-crime-rate@public/)
* [Practice file](http://bl.ocks.org/auremoser/0d84614ac07aaa47e803)
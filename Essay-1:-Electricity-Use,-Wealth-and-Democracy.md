
***


### Electricity Use, Wealth, and Democracy

Nicholas Poet

[[https://github.com/npoet/336-Data-Essays/blob/master/essay1/images/elec_gdp.png|alt=plot1]]

The above scatter plot demonstrates a relationship between electricity Consumption and GDP per capita. The data points in the plot follow a general linear pattern, suggesting that higher levels of Electricity consumption per capita indicates a higher per capita GDP level. The United States can be found at the yellow indicator, with the world average marked in red. Some developing nations with lower GDP have above average electricity usage figures likely due to the energy-intensive industries (mining, oil exploration, etc) that their economies rely on. Upon further analysis, we find that the GDP and Electricity Consumption data has a very high Pearson Correlation of 0.70 (with a low p-value of 4.09e-27). This proves a (statistically significant) strong positive relationship between the two variables. The cause of this relationship, on the surface, appears to be simple math. To use more and more energy requires more wealth, as the additional energy costs more. Wealth, though, is not a distinct data point. The sort of national wealth described by GDP per capita is different from the personal wealth shown in family-level income statistics. Therefore, we cannot think of per capita GDP growth in the same way as income growth, but each indicator is necessary to draw conclusions here. The distinction is important because electricity usage is surely tied to individual access, but GDP does not necessarily represent individual interests. Rising income inequality in the late 20th and now 21st century has assured that a large percentage of the population may not see any benefits from an increase in GDP, because their wages do not rise with it. As shown in the figures below, GDP growth closely mirrored wage growth in the United States from 1945 to 1970, before greatly outpacing it (Kenworthy). 

[[http://lanekenworthy.files.wordpress.com/2008/09/slowincomegrowth-figure1-version1.png]]
[[http://lanekenworthy.files.wordpress.com/2008/09/slowincomegrowth-figure2-version1.png]]

Though a variety of postwar conditions certainly contributed to this, rising inequality reintroduced by recession in the '70s helped wage growth to slow and remain fairly stagnant (Piketty), while GDP continues to grow at a higher rate. This leads to the conclusion that the best way to view this correlation is from the perspective of national growth; that in order to grow in x amount of gdp per capita, a nation must use y additional mWh per capita. This additional energy usage can be viewed as a sign of output growth, as electricity is a necessary factor of production in any industry. 

***

[[https://github.com/npoet/336-Data-Essays/blob/master/essay1/images/elec_dem.png|alt=plot2]]

The plot of Electricity Consumption against Democratic Level yields very different looking results. There seems to be little linear correlation demonstrated between the two variables, though we find a higher concentration of countries with near-10 Democratic Level near the upper end of Electricity Consumption. This concentration of larger users of electricity at the highest Democratic Level indicates there may be some sort of relationship between increased democracy and electricity usage. However, looking at the left-hand portion of the plot, there are 17 countries at or below a Democratic Level of 0 that use greater than 1000 mWh per capita. Using the same Pearson Correlation calculation as before, we get a coefficient of 0.02 (with a p-value of 0.76), indicating little to no relationship between the data. This is easy to see in the plot. For example, the country of Bahrain (the upper-leftmost point on the plot, indicated in green) has a Polity2 score of -10 (the lowest possible), but is among the highest users of electricity in the data set. Bahrain is a major oil exporter, with oil being responsible for 86% of total budget revenues (CIA). This requires large amounts of electricity use, and as a relatively small nation by population the per capita usage numbers become skewed. This can explain the majority of countries with low Polity2 scores and high energy usage. In general it seems that democracy is a sign of higher energy use per capita, but why is this? Democracy is commonly associated with pro-labor policy, which may indicate higher levels of income and therefore a demand for electricity. 

Each of the data sets analyzed here helps us draw conclusions about how electricity use is connected with wealth and democracy.

-- In Progress --

Completion expected before September 29th, 2017.


***


### _Sources_:

_On Collecting and Visualizing Data:_ To begin this assignment, I used the World Bank Data API to collect information on GDP per Capita Figures, as well a Electricity use per Capita. Data for each is strong up to 2014, after which there are missing entries for a variety of countries. In order to assemble the most complete data sets, I chose to use the year 2014 as my focus. The data pulled from the World Bank was cleaned and parsed first into python dictionaries, then into DataFrame objects using Pandas. Data on Democratic Level was sourced from the Center for Systemic Peace INSCR Data Page, using the "Polity2" score for each nation. Using the Electricity Use data as a control set, the Dem Level and GDP sets were trimmed to match. The data is visualized using Matplotlib, and turned into a set of scatter plots. Each plot has data highlighted for the United States and World averages, as well as relevant statistical analysis including trendlines, etc. All stats used above (Pearson Correlation, etc.) were derived using the scipy stats library.

Works Cited:

Kenworthy, Lane. "GDP per Capita and Median Family Income, 1947-2007." Digital image. Economist's View. September 4, 2008. Accessed September 18, 2017. http://lanekenworthy.files.wordpress.com/2008/09/slowincomegrowth-figure1-version1.png.

Kenworthy, Lane. "Median Family Income, 1947-2007." Digital image. Economist's View. September 4, 2008. Accessed September 18, 2017. http://lanekenworthy.files.wordpress.com/2008/09/slowincomegrowth-figure2-version1.png.

Piketty, Thomas, and Arthur Goldhammer. Capital in the Twenty-first Century. Cambridge Massachusetts: Belknap Press of Harvard University Press, 2014.

"The World Factbook: BAHRAIN." Central Intelligence Agency. September 06, 2017. Accessed September 18, 2017. https://www.cia.gov/library/publications/the-world-factbook/geos/ba.html.
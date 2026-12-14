
---
layout: null
title: "Carrying the Tourism Economy: Out-of-State Visitors and Consumer Spending Across New Jersey"
---

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Carrying the Tourism Economy: Out-of-State Visitors and Consumer Spending Across New Jersey</title>

<style>
* { box-sizing: border-box; }

body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f5f6f7;
    color: #263238;
    line-height: 1.7;
}

header {
    background: #183b4e;
    color: white;
    text-align: center;
    padding: 27px 20px;
}

header h1 {
    font-size: 27px;
    line-height: 1.35;
    max-width: 950px;
    margin: 0 auto 10px;
}

header h2 {
    font-size: 15px;
    font-weight: normal;
    margin: 0 0 12px;
}

header p {
    font-size: 13px;
    margin: 2px;
}

main {
    max-width: 1150px;
    margin: auto;
    padding: 28px 20px;
}

section {
    background: white;
    padding: 25px;
    margin-bottom: 23px;
    border-radius: 8px;
}

h2 {
    color: #183b4e;
    font-size: 21px;
}

h3 {
    color: #315d70;
    font-size: 16px;
}

p { margin-bottom: 13px; }

.map-image {
    width: 100%;
    height: auto;
    display: block;
    margin: 22px auto;
}

.result {
    background: #f0f4f6;
    padding: 15px 18px;
    border-left: 4px solid #38788c;
    margin: 18px 0;
}

.result p:last-child { margin-bottom: 0; }

iframe {
    width: 100%;
    height: 720px;
    border: none;
}

a { color: #176b87; }

footer {
    text-align: center;
    padding: 20px;
    background: #183b4e;
    color: white;
    font-size: 13px;
}

@media(max-width:600px) {
    main { padding: 15px 10px; }
    section { padding: 17px; }
    header h1 { font-size: 23px; }
    iframe { height: 600px; }
}
</style>
</head>

<body>

<header>
    <h1>Carrying the Tourism Economy</h1>
    <h2>Out-of-State Visitors and Consumer Spending Across New Jersey</h2>
    <p><strong>Muhammad Zaid</strong></p>
    <p>Command-Line GIS | Dr. Will Payne</p>
</header>

<main>

<section>
<h2>Project Overview</h2>

<p>
Tourism and visitor activity contribute to local economic activity
across New Jersey. However, consumer spending is not distributed
uniformly across municipalities, and the composition of customers
may differ considerably from one place to another.
</p>

<p>
This project examines the geography and timing of consumer spending
across New Jersey municipalities during 2025. It investigates how
spending patterns relate to household income, weekend activity,
and the contribution of customers originating outside New Jersey.
</p>

<p>
By combining consumer spending data with Census socioeconomic
information and municipal geographic boundaries, the project
uses spatial analysis, statistical visualization, and an
interactive monthly map to explore these relationships.
</p>

<h3>Research Questions</h3>

<ol>
<li>
How does consumer spending vary geographically across New Jersey,
and how does it relate to municipal household income?
</li>
<li>
Do municipalities with a higher share of out-of-state customers
also exhibit a higher share of weekend spending?
</li>
<li>
How do consumer spending patterns vary across municipalities
throughout the year?
</li>
</ol>
</section>


<section>
<h2>Data and Methodology</h2>

<p>
The analysis integrates three primary sources:
</p>

<ul>
<li>
<strong>Consumer spending data:</strong> Dewey Data,
providing aggregated spending, customer origin, and
temporal spending information for 2025.
</li>
<li>
<strong>Socioeconomic data:</strong> U.S. Census Bureau
American Community Survey (ACS) 2024 five-year estimates,
including median household income.
</li>
<li>
<strong>Geographic data:</strong> U.S. Census Bureau
TIGER/Line municipal and census geographic boundaries.
</li>
</ul>

<p>
Consumer spending records were aggregated by municipality
using geographic identifiers. Spending indicators included
total spending, weekend spending share, and the share of
customers originating outside New Jersey.
</p>

<p>
Spatial joins and geographic matching were used to integrate
the spending data with Census geography. Two static maps
examine the spatial distribution of the variables, while
scatterplots and OLS regression explore their statistical
relationships. A Folium-based interactive map presents
monthly spending patterns from January through December 2025.
</p>

<p>
The final statewide spending dataset includes 557 municipalities
with matched spending information.
</p>
</section>


<section>
<h2>Map 1: Household Income and Consumer Spending</h2>

<p>
This map presents two complementary dimensions of New Jersey's
economic geography. The left panel displays median household
income across census tracts, while the right panel shows
total consumer spending aggregated by municipality.
</p>

<p>
The maps reveal substantial spatial variation in both
household income and consumer spending. Higher spending
concentrations are visible in selected municipalities rather
than being uniformly distributed throughout the state.
</p>

<img class="map-image"
src="map1_income_vs_spending.png"
alt="Household income and consumer spending across New Jersey">

<p>
Comparing these distributions provides geographic context
for investigating whether places with higher household
incomes also experience greater consumer spending.
However, the two panels represent different geographic
units and should be interpreted as complementary spatial
patterns rather than directly equivalent measurements.
</p>
</section>


<section>
<h2>Scatterplot 1: Household Income and Consumer Spending</h2>

<p>
This scatterplot examines the relationship between median
household income and total consumer spending across
municipalities. Each point represents a municipality,
and the fitted regression line illustrates the estimated
linear relationship.
</p>

<img class="map-image"
src="download%20(1).png"
alt="Municipal median household income and total consumer spending scatterplot">

<div class="result">
<h3>Statistical Results</h3>
<p><strong>R-squared:</strong> 0.001</p>
<p><strong>p-value:</strong> 0.443</p>
<p>
The regression identifies no statistically significant
linear relationship between median household income and
total consumer spending.
</p>
</div>

<p>
The very low R-squared indicates that household income
explains almost none of the observed variation in total
consumer spending in this model. The result suggests that
municipal consumer spending cannot be understood through
household income alone.
</p>

<p>
Other factors, including visitor activity, commercial
concentration, population, and local economic activity,
may contribute to differences in spending across municipalities.
These factors would require additional analysis to evaluate.
</p>
</section>


<section>
<h2>Map 2: Weekend Spending and Out-of-State Customers</h2>

<p>
This bivariate map examines two dimensions of consumer
activity: the share of weekend spending and the share
of customers originating outside New Jersey.
</p>

<p>
Municipalities are classified into low, medium, and high
categories for each variable. The combined color scheme
identifies places where weekend spending and out-of-state
customer shares occur together at different levels.
</p>

<img class="map-image"
src="map2_weekend_vs_outofstate.png"
alt="Bivariate map of weekend spending and out-of-state customers across New Jersey">

<p>
The spatial distribution illustrates that the relationship
between visitor composition and weekend spending varies
across the state. Some municipalities exhibit relatively
high values for both indicators, while others show different
combinations of weekend activity and out-of-state customer
shares.
</p>

<p>
This approach helps identify geographic differences that
would be less apparent when examining either variable
independently.
</p>
</section>


<section>
<h2>Scatterplot 2: Out-of-State Customers and Weekend Spending</h2>

<p>
This scatterplot investigates whether municipalities with
a greater share of out-of-state customers also have a greater
share of weekend spending. Each point represents a municipality,
and the fitted regression line summarizes the overall
relationship.
</p>

<img class="map-image"
src="download.png"
alt="Relationship between out-of-state customers and weekend spending">

<div class="result">
<h3>Statistical Results</h3>
<p><strong>R-squared:</strong> 0.232</p>
<p><strong>p-value:</strong> Less than 0.001</p>
<p><strong>Observations:</strong> 556 municipalities</p>
<p>
The regression identifies a positive and statistically
significant relationship between out-of-state customer
share and weekend spending share.
</p>
</div>

<p>
The positive slope indicates that municipalities with
higher shares of out-of-state customers tend, on average,
to have higher shares of weekend spending.
</p>

<p>
The R-squared value indicates that approximately 23.2%
of the variation in weekend spending share is explained
by the out-of-state customer share in this linear model.
This is a considerably stronger association than the
relationship observed between household income and
total consumer spending.
</p>

<p>
The findings suggest that visitor composition is an
important dimension to consider when examining the
temporal geography of consumer spending. However,
the association does not establish causation.
</p>
</section>


<section>
<h2>Interactive Map: Monthly Spending Patterns, 2025</h2>

<p>
The interactive map extends the static analysis by allowing
users to explore monthly consumer spending across New Jersey
municipalities from January through December 2025.
</p>

<p>
Use the month slider to examine changes throughout the year.
Selecting or hovering over municipalities provides additional
information about total spending, weekend and weekday spending,
and the distribution of in-state and out-of-state customers.
</p>

<iframe
src="interactive_map.html"
title="Interactive monthly consumer spending map">
</iframe>

<p>
<a href="interactive_map.html" target="_blank">
<strong>Open the interactive map in a separate window</strong>
</a>
</p>
</section>


<section>
<h2>Overall Findings and Conclusion</h2>

<p>
The analysis reveals that consumer spending across New Jersey
is geographically uneven and that different socioeconomic
and customer-origin indicators provide different insights
into this variation.
</p>

<ol>
<li>
<strong>Household income alone does not explain total spending.</strong>
The income-spending regression produces an R-squared of
0.001 and a p-value of 0.443, indicating no statistically
significant linear relationship in the model.
</li>

<li>
<strong>Out-of-state customer share is positively associated
with weekend spending.</strong> The second regression
produces an R-squared of 0.232 and a p-value below 0.001.
Municipalities with larger out-of-state customer shares
tend to have larger weekend spending shares.
</li>

<li>
<strong>Geographic differences matter.</strong> The bivariate
map illustrates that weekend spending and out-of-state
customer shares combine in different ways across municipalities.
</li>

<li>
<strong>Spending patterns also vary over time.</strong>
The interactive map makes it possible to explore monthly
differences throughout 2025 rather than relying exclusively
on annual aggregates.
</li>
</ol>

<p>
Taken together, the findings suggest that consumer spending
patterns cannot be explained by household income alone.
Customer origin and the timing of spending provide additional
perspectives on the geography of local economic activity.
The results also highlight the value of combining spatial
analysis and statistical methods to understand the relationship
between local economies and visitor activity.
</p>
</section>


<section>
<h2>Limitations</h2>

<ul>
<li>
Aggregated consumer spending data describe observed
commercial activity and do not directly measure household
income, individual expenditure, or the economic contribution
of tourism alone.
</li>
<li>
The analysis identifies statistical associations, not
causal relationships.
</li>
<li>
The income and spending maps use different geographic
units, which limits direct spatial comparison.
</li>
<li>
Customer origin and spending measures depend on the
coverage and classification of the underlying dataset.
</li>
<li>
The analysis covers 2025 and should not automatically
be interpreted as representative of other years.
</li>
</ul>
</section>


<section>
<h2>Data Sources</h2>

<ul>
<li>Dewey Data – Aggregated consumer spending data, 2025.</li>
<li>
<a href="https://www.census.gov/programs-surveys/acs">
U.S. Census Bureau – American Community Survey
</a>
(2024 ACS 5-Year Estimates).
</li>
<li>
<a href="https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html">
U.S. Census Bureau – TIGER/Line Geographic Boundaries
</a>.
</li>
</ul>

</section>

</main>

<footer>
Muhammad Zaid | Command-Line GIS | Dr. Will Payne
</footer>

</body>
</html>



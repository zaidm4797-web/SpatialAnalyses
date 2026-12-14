
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>New Jersey Spending Maps</title>

  <style>
    body {
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      background: #f6f5f1;
      color: #222;
    }

    header {
      background: #2a5a5b;
      color: white;
      padding: 40px 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-size: 32px;
    }

    main {
      max-width: 1100px;
      margin: 0 auto;
      padding: 20px;
    }

    section {
      background: white;
      margin: 30px 0;
      padding: 25px;
      border-radius: 8px;
      box-shadow: 0 1px 4px rgba(0,0,0,.1);
    }

    section h2, section h3 {
      color: #2a5a5b;
    }

    section h2 {
      margin-top: 0;
    }

    .description {
      line-height: 1.6;
    }

    section img {
      width: 100%;
      height: auto;
      display: block;
    }

    .map2 img {
      max-width: 750px;
      margin: 0 auto;
    }

    .regression img {
      max-width: 850px;
      margin: 20px auto;
    }

    .results {
      background: #f6f5f1;
      padding: 18px;
      border-radius: 6px;
      line-height: 1.7;
      margin-top: 20px;
    }

    iframe {
      width: 100%;
      height: 650px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }

    .fullscreen-link {
      display: inline-block;
      margin-top: 10px;
      color: #2a5a5b;
    }

    footer {
      text-align: center;
      padding: 20px;
      color: #777;
      font-size: 14px;
    }
  </style>
</head>

<body>

<header>
  <h1>Consumer Spending Across New Jersey (2025)</h1>
</header>

<main>

<section>
  <h2>Project Overview</h2>

  <p class="description">
    This project examines consumer spending patterns across New Jersey
    municipalities using 2025 transaction data. It explores the relationship
    between household income, consumer spending, weekend spending patterns,
    and customer origins. The maps combine geographic visualization with
    statistical analysis to examine differences in consumer activity across
    the state.
  </p>
</section>

<section>
  <h2>Map 1: Household Income and Consumer Spending</h2>

  <p class="description">
    This map compares median household income across census tracts with
    total observed consumer spending across municipalities. It provides
    a geographic perspective on the relationship between local household
    socioeconomic conditions and consumer spending activity.
  </p>

  <img src="map1_income_vs_spending.png"
       alt="Median household income by census tract and total consumer spending by municipality in New Jersey">
</section>

<section class="map2">
  <h2>Map 2: Weekend Spending and Out-of-State Customers</h2>

  <p class="description">
    This bivariate map examines the geographic relationship between
    weekend spending share and the share of classified customers whose
    home locations are outside New Jersey. Municipalities are classified
    into three levels for each variable, producing a combined
    nine-category visualization.
  </p>

  <img src="map2_weekend_vs_outofstate.png"
       alt="Bivariate map of weekend spending share and out-of-state customer share across New Jersey municipalities">

  <div class="regression">
    <h3>Statistical Analysis: Regression Results</h3>

    <p class="description">
      An ordinary least squares regression was conducted to examine
      whether municipalities with a higher share of out-of-state customers
      also tend to have a higher share of weekend spending. The analysis
      includes 556 municipalities.
    </p>

    <img src="map2_regression.png"
         alt="Scatterplot showing the relationship between out-of-state customer share and weekend spending share, with a fitted regression line">

    <div class="results">
      <strong>Key findings</strong>
      <ul>
        <li>Regression coefficient: 0.1488</li>
        <li>R-squared: 0.232</li>
        <li>Statistical significance: p less than 0.001</li>
        <li>Observations: 556 municipalities</li>
      </ul>

      The results indicate a positive and statistically significant
      association between out-of-state customer share and weekend
      spending share. A one-percentage-point increase in out-of-state
      customer share is associated with an estimated 0.149-percentage-point
      increase in weekend spending share.

      The model explains 23.2% of the variation in weekend spending
      share across municipalities.
    </div>

    <p class="description">
      <strong>Interpretation and limitation:</strong>
      This relationship is an association and does not establish
      causation. Out-of-state customer share is calculated using
      customer counts with classified origins, rather than the dollar
      value of spending attributable to out-of-state customers.
      The results therefore describe the relationship between customer
      origins and the temporal distribution of observed spending,
      not the direct contribution of out-of-state customers to total
      spending dollars.
    </p>
  </div>
</section>

<section>
  <h2>Map 3: Monthly Spending (Interactive)</h2>

  <p class="description">
    This interactive map displays monthly consumer spending across
    New Jersey municipalities from January through December 2025.
    Users can explore changes over time using the month slider,
    hover over municipalities for summary information, and click
    municipalities to view additional spending and customer-origin
    statistics. The map includes a basemap for geographic context.
  </p>

  <iframe src="interactive_map.html"
          title="Interactive monthly spending map"></iframe>

  <a class="fullscreen-link"
     href="interactive_map.html"
     target="_blank">
    Open the interactive map in full screen
  </a>
</section>

<section>
  <h2>Data Sources and Methodology</h2>

  <p class="description">
    Consumer spending data were obtained through Dewey Data.
    The analysis uses observed transaction-based spending measures
    aggregated to New Jersey municipalities and months for 2025.
    Customer-origin measures distinguish between customers located
    within New Jersey and those located outside the state, where
    origin information was available.
  </p>

  <p class="description">
    Median household income data were obtained from the U.S. Census
    Bureau's American Community Survey. Geographic boundaries were
    used to organize the socioeconomic and spending data for
    geographic visualization.
  </p>

  <p class="description">
    The maps use different geographic units depending on the
    underlying data. Household income is represented at the census
    tract level, while consumer spending and customer-origin
    measures are aggregated at the municipal level.
  </p>

  <p class="description">
    The regression analysis for Map 2 uses municipal weekend
    spending share as the dependent variable and out-of-state
    customer share as the independent variable. Heteroscedasticity-robust
    standard errors (HC3) were used.
  </p>

  <p class="description">
    Transaction-based spending measures represent observed activity
    in the available dataset and should not be interpreted as a
    complete measure of all consumer spending or total economic
    activity within each municipality.
  </p>
</section>

</main>

<footer>
  Muhammad Zaid, Final Project
</footer>

</body>
</html>


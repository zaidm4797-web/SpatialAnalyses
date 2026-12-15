
---
layout: null
---

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carrying the Tourism Economy</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #f5f6f7;
            color: #263238;
            line-height: 1.6;
        }

        main {
            max-width: 1150px;
            margin: auto;
            padding: 30px 20px;
        }

        section {
            background: white;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 7px rgba(0,0,0,0.06);
        }

        h1 {
            color: #183b4e;
            font-size: 30px;
            margin: 0 0 5px;
        }

        h2 {
            color: #183b4e;
            font-size: 23px;
            margin-top: 0;
        }

        h3 {
            color: #31576a;
            font-size: 18px;
        }

        .subtitle {
            font-size: 18px;
            margin: 5px 0;
        }

        .credit {
            color: #596970;
            font-size: 14px;
            margin-bottom: 20px;
        }

        .map-image {
            display: block;
            width: 100%;
            height: auto;
            margin: 20px auto;
        }

        iframe {
            width: 100%;
            height: 700px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }

        .map-link {
            color: #176b87;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #183b4e;
            color: white;
            font-size: 14px;
        }
    </style>
</head>

<body>

<main>

    <!-- PROJECT OVERVIEW AND TITLE -->
    <section>
        <h1>Carrying the Tourism Economy</h1>

        <p class="subtitle">
            Out-of-State Visitors and Consumer Spending Across the New Jersey Shore
        </p>

        <p class="credit">
            Muhammad Zaid | Command-Line GIS | Dr. Will Payne
        </p>

        <h2>Project Overview</h2>

        <p>
            This project examines the geography of consumer spending across
            New Jersey municipalities, with particular attention to the role
            of visitors from outside the state. It explores how household
            income, weekend spending, and customer origins relate to local
            consumer spending patterns.
        </p>

        <p>
            Using consumer spending data, American Community Survey estimates,
            and municipal boundaries, the project combines static maps,
            statistical analysis, and an interactive monthly map to examine
            differences in local spending patterns.
        </p>
    </section>


    <!-- MAP 1 -->
    <section>
        <h2>Map 1: Household Income and Consumer Spending</h2>

        <p>
            This map compares median household income with total consumer
            spending across New Jersey municipalities. It provides
            geographical context for examining whether higher-income
            municipalities also experience greater consumer spending.
        </p>

        <img
            <img src="./map1_income_vs_spending.png"
            alt="Map 1: Household Income and Consumer Spending"
            class="map-image">
    </section>


    <!-- SCATTERPLOT 1 -->
    <section>
        <h2>Scatterplot 1: Household Income and Consumer Spending</h2>

        <p>
            This scatterplot examines the relationship between median
            household income and total consumer spending.
        </p>

        <p>
            The regression analysis indicates a very weak and statistically
            insignificant linear relationship. The model has an R-squared
            value of 0.001 and a p-value of 0.443. Household income alone
            therefore explains very little of the variation in municipal
            consumer spending.
        </p>

        <img
            src="download%20%281%29.png"
            alt="Scatterplot 1: Household income and consumer spending"
            class="map-image">
    </section>


    <!-- MAP 2 -->
    <section>
        <h2>Map 2: Weekend and Out-of-State Spending Patterns</h2>

        <p>
            This map illustrates differences in weekend spending and the
            share of customers originating outside New Jersey. It highlights
            the geographic variation in visitor-related economic activity
            across municipalities.
        </p>

        <img
            src="map2_weekend_vs_outofstate.png"
            alt="Map 2: Weekend and out-of-state spending patterns"
            class="map-image">
    </section>


    <!-- SCATTERPLOT 2 -->
    <section>
        <h2>Scatterplot 2: Out-of-State Customers and Weekend Spending</h2>

        <p>
            This scatterplot examines the relationship between the share
            of out-of-state customers and the share of consumer spending
            occurring on weekends across municipalities.
        </p>

        <img
            src="download.png"
            alt="Scatterplot 2: Out-of-state customers and weekend spending"
            class="map-image">
    </section>


    <!-- INTERACTIVE MAP -->
    <section>
        <h2>Interactive Map: Monthly Consumer Spending Patterns</h2>

        <p>
            Explore monthly variations in consumer spending across New Jersey
            municipalities during 2025. Use the month slider and select
            municipalities to examine total spending, weekday and weekend
            spending, and customer origins.
        </p>

        <iframe
            src="interactive_map.html"
            title="Interactive monthly consumer spending map">
        </iframe>

        <p>
            <a class="map-link" href="interactive_map.html" target="_blank">
                Open the interactive map in a separate window
            </a>
        </p>
    </section>


    <!-- DATA SOURCES -->
    <section>
        <h2>Data Sources and Methodology</h2>

        <h3>Consumer Spending Data</h3>
        <p>
            Consumer spending data were obtained from Dewey Data. The
            dataset provides information on spending, customer counts,
            customer origins, and temporal spending patterns.
        </p>

        <h3>American Community Survey</h3>
        <p>
            Median household income estimates were obtained from the
            U.S. Census Bureau's American Community Survey.
        </p>

        <h3>Municipal Boundaries</h3>
        <p>
            New Jersey municipal boundary data were used to aggregate
            and visualize spending patterns geographically.
        </p>

        <h3>Data Processing</h3>
        <p>
            The datasets were cleaned, processed, and joined using
            geographic identifiers. Spending records were aggregated
            by municipality and month. Customer-origin information
            was used to distinguish in-state and out-of-state customers.
        </p>

        <p>
            Differences in geographic coverage, unmatched municipality
            names, and missing observations may affect comparisons.
            Municipalities without usable spending records are not
            represented in the spending analysis.
        </p>
    </section>

</main>

<footer>
    Muhammad Zaid | Command-Line GIS | Rutgers University
</footer>

</body>
</html>




</body>
</html>



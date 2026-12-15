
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
            padding: 35px 20px;
        }

        section {
            background: white;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 8px;
        }

        h1 {
            color: #183b4e;
            font-size: 30px;
            margin: 0 0 5px;
        }

        h2 {
            color: #183b4e;
            margin-top: 0;
        }

        .project-subtitle {
            font-size: 18px;
            font-weight: normal;
            margin: 0 0 10px;
        }

        .credit {
            font-size: 14px;
            color: #596970;
            margin-bottom: 20px;
        }

        .map-image {
            width: 100%;
            height: auto;
            display: block;
            margin: 20px auto;
        }

        iframe {
            width: 100%;
            height: 700px;
            border: none;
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
            font-size: 13px;
        }
    </style>
</head>

<body>

<main>

    <!-- PROJECT TITLE AND OVERVIEW -->
    <section>
        <h1>Carrying the Tourism Economy</h1>

        <p class="project-subtitle">
            Out-of-State Visitors and Consumer Spending Across the New Jersey Shore
        </p>

        <p class="credit">
            Muhammad Zaid | Command-Line GIS | Dr. Will Payne
        </p>

        <hr>

        <h2>Project Overview</h2>

        <p>
            This project examines consumer spending patterns across New Jersey
            municipalities during 2025, with particular attention to the
            relationship between local household income, weekend spending,
            and customers visiting from outside the state.
        </p>

        <p>
            Using aggregated consumer spending data and American Community
            Survey information, the analysis explores how spending varies
            geographically and temporally across municipalities. Static maps,
            statistical visualizations, and an interactive monthly map are
            used to investigate these patterns.
        </p>
    </section>


    <!-- MAP 1: STATIC MAP -->
    <section>
        <h2>Map 1: Household Income and Consumer Spending</h2>

        <p>
            This map shows the geographic distribution of median household
            income and total consumer spending across New Jersey municipalities.
            It provides a spatial overview of how economic conditions and
            consumer activity vary across the state.
        </p>

        <img
            src="map%201.png"
            alt="Map 1: Household Income and Consumer Spending"
            class="map-image">
    </section>


    <!-- SCATTERPLOT 1 -->
    <section>
        <h2>Scatterplot 1: Household Income and Consumer Spending</h2>

        <p>
            This scatterplot examines the relationship between municipal
            median household income and total consumer spending. Each point
            represents a municipality, while the fitted regression line
            illustrates the overall linear relationship.
        </p>

        <img
            src="download%20(1).png"
            alt="Scatterplot 1: Household Income and Consumer Spending"
            class="map-image">

        <p>
            The OLS regression does not identify a statistically significant
            linear relationship between median household income and total
            consumer spending (R-squared = 0.001, p = 0.443).
            Household income alone explains very little of the variation
            in municipal consumer spending.
        </p>
    </section>


    <!-- MAP 2: STATIC MAP -->
    <section>
        <h2>Map 2: Weekend and Out-of-State Spending Patterns</h2>

        <p>
            This map illustrates the geographic distribution of weekend
            spending and the share of customers originating outside New Jersey.
            It highlights differences in consumer activity and visitor
            composition across municipalities.
        </p>

        <img
            src="map2_weekend_vs_outofstate.png"
            alt="Map 2: Weekend and Out-of-State Spending Patterns"
            class="map-image">
    </section>


    <!-- SCATTERPLOT 2 -->
    <section>
        <h2>Scatterplot 2: Out-of-State Customers and Weekend Spending</h2>

        <p>
            This scatterplot explores the relationship between the share
            of out-of-state customers and the share of weekend spending
            across New Jersey municipalities. It helps examine whether
            municipalities with a greater proportion of visitors from
            outside the state also exhibit higher weekend spending shares.
        </p>

        <img
            src="download%20(2).png"
            alt="Scatterplot 2: Out-of-State Customers and Weekend Spending"
            class="map-image">
    </section>


    <!-- INTERACTIVE MAP -->
    <section>
        <h2>Interactive Map: Monthly Spending Patterns</h2>

        <p>
            This interactive map presents monthly consumer spending patterns
            across New Jersey municipalities from January through December
            2025. Use the month slider to explore changes over time. Click
            individual municipalities to view additional information,
            including total spending, weekday and weekend spending, and
            in-state and out-of-state customers.
        </p>

        <iframe
            src="interactive_map.html"
            title="Interactive Monthly Spending Map">
        </iframe>

        <p>
            <a class="map-link"
               href="interactive_map.html"
               target="_blank">
                Open the interactive map in a new window
            </a>
        </p>
    </section>


    <!-- DATA SOURCES -->
    <section>
        <h2>Data Sources</h2>

        <ul>
            <li>
                <strong>Dewey Data:</strong>
                Aggregated consumer spending data for 2025.
            </li>

            <li>
                <strong>U.S. Census Bureau:</strong>
                American Community Survey socioeconomic data.
            </li>

            <li>
                <strong>New Jersey Geographic Boundaries:</strong>
                Municipal boundary data used for spatial analysis.
            </li>
        </ul>
    </section>

</main>

<footer>
    Muhammad Zaid | Command-Line GIS | Dr. Will Payne
</footer>

</body>
</html>




</body>
</html>



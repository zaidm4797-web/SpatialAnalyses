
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

        h2 {
            color: #183b4e;
        }

        .project-title {
            color: #183b4e;
            font-size: 30px;
            margin: 0 0 5px;
        }

        .project-subtitle {
            color: #526875;
            font-size: 17px;
            font-weight: normal;
            margin: 0 0 10px;
        }

        .project-credit {
            font-size: 13px;
            color: #647780;
            margin-bottom: 20px;
        }

        hr {
            border: 0;
            border-top: 1px solid #dce2e5;
            margin: 20px 0;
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
        <h1 class="project-title">
            Carrying the Tourism Economy
        </h1>

        <h2 class="project-subtitle">
            Out-of-State Visitors and Consumer Spending Across the New Jersey Shore
        </h2>

        <p class="project-credit">
            Muhammad Zaid | Command-Line GIS | Dr. Will Payne
        </p>

        <hr>

        <h2>Project Overview</h2>

        <p>
            Tourism plays an important role in the New Jersey Shore's
            local economy. This project examines geographic differences
            in consumer spending, the contribution of out-of-state
            customers, and variations in spending patterns across
            municipalities.
        </p>

        <p>
            Using aggregated consumer spending data from Dewey Data,
            alongside Census socioeconomic data, the analysis explores
            how spending patterns vary geographically and temporally.
        </p>
    </section>


    <!-- MAP 1: STATIC MAP -->
    <section>
        <h2>Map 1: Household Income and Consumer Spending</h2>

        <p>
            This map shows the geographic distribution of median
            household income and total consumer spending across
            New Jersey municipalities. It provides a spatial overview
            of how economic conditions and consumer activity vary
            across the state.
        </p>

        <img class="map-image"
             src="download.png"
             alt="Map of household income and consumer spending">
    </section>


    <!-- SCATTERPLOT 1 -->
    <section>
        <h2>Scatterplot 1: Household Income and Consumer Spending</h2>

        <p>
            This scatterplot examines the relationship between
            municipal median household income and total consumer
            spending. Each point represents a municipality, while
            the fitted line illustrates the estimated linear
            relationship from the OLS regression.
        </p>

        <img class="map-image"
             src="download%20(1).png"
             alt="OLS scatterplot of median household income and total consumer spending">

        <p>
            The regression does not identify a statistically
            significant relationship between median household
            income and total consumer spending (R-squared = 0.001;
            p-value = 0.443).
        </p>
    </section>


    <!-- MAP 2: STATIC MAP -->
    <section>
        <h2>Map 2: Weekend and Out-of-State Spending Patterns</h2>

        <p>
            This map explores the geographic distribution of weekend
            spending and the share of customers originating outside
            New Jersey. It highlights differences in spending patterns
            and visitor composition across municipalities.
        </p>

        <img class="map-image"
             src="map2_weekend_vs_outofstate.png"
             alt="Map of weekend and out-of-state spending patterns">
    </section>


    <!-- SCATTERPLOT 2 -->
    <section>
        <h2>Scatterplot 2: Out-of-State Customers and Weekend Spending</h2>

        <p>
            This scatterplot examines the relationship between the
            share of out-of-state customers and the share of weekend
            spending across municipalities. It provides an additional
            perspective on how visitor composition relates to
            temporal spending patterns.
        </p>

        <img class="map-image"
             src="download%20(2).png"
             alt="Scatterplot of out-of-state customer share and weekend spending share">
    </section>


    <!-- INTERACTIVE MAP -->
    <section>
        <h2>Interactive Map: Monthly Spending Patterns</h2>

        <p>
            Explore monthly variations in consumer spending across
            New Jersey municipalities throughout 2025. Use the month
            slider to examine changes over time and select individual
            municipalities to view spending totals, weekday and weekend
            spending, and in-state and out-of-state customer statistics.
        </p>

        <iframe src="interactive_map.html"
                title="Interactive New Jersey spending map">
        </iframe>

        <p>
            <a class="map-link"
               href="interactive_map.html"
               target="_blank">
                Open interactive map in a new window
            </a>
        </p>
    </section>


    <!-- DATA SOURCES -->
    <section>
        <h2>Data Sources</h2>

        <ul>
            <li>Dewey Data – Aggregated consumer spending data.</li>
            <li>U.S. Census Bureau – American Community Survey socioeconomic data.</li>
            <li>New Jersey municipal geographic boundaries.</li>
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



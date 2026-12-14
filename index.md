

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

        header {
            background: #183b4e;
            color: white;
            text-align: center;
            padding: 55px 20px;
        }

        header h1 {
            font-size: 36px;
            margin: 0 0 12px;
        }

        header h2 {
            font-size: 19px;
            font-weight: normal;
            margin: 0 0 25px;
        }

        header p {
            margin: 5px;
            font-size: 15px;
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
        }

        h2 {
            color: #183b4e;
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

<header>
    <h1>Carrying the Tourism Economy</h1>

    <h2>Out-of-State Visitors and Consumer Spending Across the New Jersey Shore</h2>

    <p><strong>Muhammad Zaid</strong></p>
    <p>Command-Line GIS | Dr. Will Payne</p>
</header>

<main>

    <section>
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

    <section>
        <h2>Map 1: Household Income and Consumer Spending</h2>

        <p>
            This map examines the relationship between municipal
            median household income and total consumer spending.
        </p>

        <img class="map-image"
             src="map1_income_vs_spending.png"
             alt="Median household income and consumer spending map">
    </section>

    <section>
        <h2>Map 2: Weekend and Out-of-State Spending Patterns</h2>

        <p>
            This map explores the geographic distribution of weekend
            spending and the share of customers originating outside
            New Jersey.
        </p>

        <img class="map-image"
             src="map2_weekend_vs_outofstate.png"
             alt="Weekend and out-of-state spending map">
    </section>

    <section>
        <h2>Scatterplot: Out-of-State Customers and Weekend Spending</h2>

        <p>
            This scatterplot examines the relationship between the
            share of out-of-state customers and the share of weekend
            spending across municipalities.
        </p>

        <img class="map-image"
             src="scatterplot.png"
             alt="Scatterplot of out-of-state customer share and weekend spending share">
    </section>

    <section>
        <h2>Interactive Map: Monthly Spending Patterns</h2>

        <p>
            Explore monthly variations in consumer spending across
            New Jersey municipalities. Use the month slider and
            municipality pop-ups to examine spending totals,
            weekend spending, and customer origins.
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

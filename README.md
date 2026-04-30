Apex Analytics is a university semester project developed for the Probability & Statistics course (Spring 2026). The project focuses on analyzing real-world football (soccer) player performance data using statistical methods including descriptive statistics, probability distributions, confidence intervals, and regression modeling. The insights are presented through a clean, interactive web application.
📊 Dataset Variables
We selected 5 key performance variables from real-world football data to drive our statistical analysis:
1. ⚽ Goals Scored
The number of goals a player scores per match or across a season.
Goals scored follow a Poisson distribution, making it an ideal variable for probability modeling. It also serves as the primary dependent variable in our regression analysis — helping predict player impact based on other performance metrics.
2. 🎯 Pass Accuracy (%)
The percentage of passes successfully completed by a player per match.
This variable reflects a player's technical consistency and decision-making. It is used for confidence interval estimation and helps differentiate performance across positions — with midfielders typically having the highest accuracy and forwards the lowest.
3. 🏃 Distance Covered per Match (km)
The total distance (in kilometers) a player covers during a single match.
Outfield players typically cover between 9 to 13 km per game. This continuous variable is used for descriptive statistical analysis (mean, median, standard deviation) and is a strong indicator of a player's work rate and fitness level.
4. 🥅 Shots on Target
The number of shots a player takes that are directed on goal per match.
Like goals scored, this variable follows a Poisson distribution and is strongly correlated with goal output. It is used in regression modeling to predict goals and analyze attacking efficiency across different player positions.
5. 🛡️ Tackles Won
The number of successful tackles a player completes per match.
This variable captures defensive contribution and is used to compare performance across defensive and midfield roles. It is analyzed using probability distributions and contributes to a multi-variable regression model assessing overall player effectiveness.# Player-Performance-Analyser
A university statistics project analyzing real-world football performance data using probability, regression modeling, and descriptive statistics — built with Python and visualized through an interactive web app.

## Sharath Raja

Product designer in Chicago. I research, design, and prototype in code.

My recent work is about when people should trust what an AI tells them. I'm also studying data science and machine learning, so I can argue with the model on its own terms.

[Design Portfolio](https://sharathraja.com/r/github) · [LinkedIn](https://www.linkedin.com/in/sharathraja/)

### Selected projects

These projects started as coursework in TripleTen's Data Scientist program. The briefs and datasets come from the course. I've since extended several of the analyses and documented those additions in each repository.

**[What were used cars listed for?](https://github.com/SSRaja/car-sales-dashboard)** · [Live app](https://car-sales-dashboard-vpkd.onrender.com)

A dashboard over 51,525 US used car ads posted from May 2018 through April 2019. Pick a vehicle type and it tells you what sellers were asking, how asking prices differ between low-mileage and high-mileage ads, and how long listings stayed online, with the answer written above each chart. The dashboard only shows mileage-band medians for groups of at least 20 ads and explains which listings each chart excludes. Streamlit, Plotly, pytest.

**[Beta Bank: which customers leave](https://github.com/SSRaja/beta-bank-churn)**

A classifier for a problem where one customer in five left. The random forest scored F1 0.630 and AUC-ROC 0.862 on the held-out test set, and a mean F1 of 0.608 in 5-fold cross-validation on the other 8,000 rows. The README shows the precision and recall behind those scores and how the class imbalance was handled. scikit-learn.

**[Zuber: does rain slow rides to the airport?](https://github.com/SSRaja/zuber-taxi-rides-chicago)**

SQL and hypothesis testing on Chicago taxi rides. Saturday rides from the Loop to O'Hare took about 7 minutes longer in rain. The project is about why that result is weaker than it looks: the rain fell on two Saturdays, and once each start hour counts once the difference is no longer significant. SQL, pandas, SciPy.

**[Instacart: what goes into the cart first](https://github.com/SSRaja/instacart-shopping-analysis)**

Exploratory analysis of grocery orders. Bananas are added to the cart first more often than anything else, but they are also in the most orders. Measured against chance, bananas and whole milk go in first about twice as often as expected, and among products ordered at least 1,000 times, 14 of the 15 with the highest ratio are kinds of milk. I proposed an experiment to test whether changing the order products appear in the app affects what shoppers add first. pandas, Matplotlib.

### More coursework

- [video-game-sales-analysis](https://github.com/SSRaja/video-game-sales-analysis): platform, genre and regional sales for planning a 2017 campaign, comparing the same titles across platforms.
- [megaline-plan-revenue](https://github.com/SSRaja/megaline-plan-revenue): which of two phone plans brings in more per customer, and what changes when months without usage are counted.
- [megaline-plan-recommender](https://github.com/SSRaja/megaline-plan-recommender): a first classifier, and why predicting the plan someone has is not the same as recommending one.
- [music-listening-habits](https://github.com/SSRaja/music-listening-habits): a first pandas project, comparing listening in two cities.

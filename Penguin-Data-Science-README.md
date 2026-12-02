# Penguin Body Mass Analysis

Which factor matters most for a penguin's body mass: its species, its sex, its island, or its physical features? This project explores that question with the Palmer Penguins dataset, using exploratory data analysis and a linear regression model.

Final project for CS 490, Southern Illinois University Edwardsville, May 2026.

**Full report:** [CS 490 Final - Cisler.pdf](CS%20490%20Final%20-%20Cisler.pdf)

## Data

- **Dataset:** Palmer Penguins, loaded through the seaborn library (about 400 penguins).
- **Numeric features:** flipper length, bill length, bill depth and body mass.
- **Categorical features:** sex, species (Adelie, Chinstrap, Gentoo) and island (Torgersen, Biscoe, Dream).
- **Cleaning:** rows with missing values were dropped with `dropna`.

## Methods

1. **Exploratory analysis:** a body mass histogram, scatter plots of each physical feature against body mass, average body mass by sex, island and species, a species pairplot, and a correlation heatmap.
2. **Machine learning:** a supervised linear regression model built with scikit-learn. Categorical variables were one-hot encoded and features were standardized. The data was split 80/20 into training and test sets.
3. **Feature ranking:** model coefficients were ranked by absolute value to see which factors weigh most on body mass.

## Key findings

- **Model accuracy:** the model reached an R² of 0.896 and a mean absolute error of 196.2 g on the test set. It tends to slightly underestimate body mass.
- **Strongest correlations:** body mass correlates most strongly with flipper length (0.87) and being a Gentoo (0.82).
- **Average mass by group:**
  - Gentoo penguins average 5,092 g, against 3,733 g for Chinstrap and 3,706 g for Adelie.
  - Male penguins average 4,545 g and female penguins 3,862 g.
- **Top model factors:** species Gentoo, then flipper length, then sex (male).
- **Conclusion:** physical features play a large part, but species is the biggest single factor in body mass. That fits, since larger species naturally have larger features.
- **Limitation:** the dataset is small, with about 400 penguins. A larger dataset with more measurements would allow deeper analysis.

## How to run

1. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Open `CS490-Cisler.ipynb` in Jupyter and run all cells. The dataset loads automatically through seaborn.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, Jupyter Notebook

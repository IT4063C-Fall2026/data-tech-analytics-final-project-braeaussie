# The Impact of Rising Tuition on Student Loan Debt
<!-- Edit the title above with your project title -->

## Project Overview
How have rising tuition costs impacted student loan debt over the years, based on average student/household income?

Higher education costs in the United States have risen steadily for decades, outpacing wage growth and household income. As tuition increases, students rely more heavily on loans, leading to long-term financial strain, delayed homeownership, reduced savings, and widening socioeconomic gaps. This project aims to address the core problem: Is the growth in student loan debt primarily driven by rising tuition, stagnant income, or both? How has affordability changed over time?

This topic is important because student loan debt exceeds $1.8 trillion nationally (https://educationdata.org/student-loan-debt-statistics). Tuition appears to have grown faster than inflation and median household income. Policymakers, universities, and families need evidence-based insight into affordability trends because understanding debt-to-income ratios helps evaluate long-term financial burden and equity impacts.

This project seeks to answer:
- How have average tuition costs changed over the past 20-30 years?
- How has student loan debt changed over the same period?
- How have median student/household incomes changed over time?
- Does tuition growth correlate with student loan debt growth?
- Has student loan debt grown faster than income?
- How has affordability changed?
	- Tuition as a percentage of median income
	- Average debt as a percentage of median income
- Are certain income groups disproportionately affected?

What an answer could look like:

TUITION VS INCOME OVER TIME (LINE CHART)
```text
Income ↑
$90k |                               _____________
$80k |                        ______/
$70k |                 ______/
$60k |          ______/
$50k |   ______/
$40k |__/
       2000   2005   2010   2015   2020   2025

Tuition ↑
$14k |                               __________________
$12k |                        ______/
$10k |                 ______/
 $8k |          ______/
 $6k |   ______/
 $4k |__/
```

Interpretation: Tuition rises faster than income, leading to a decline in affordability

Three machine learning algorithms are evaluated in this project: Linear Regression, Ridge Regression, and Random Forest Regression. A preprocessing pipeline was implemented using Scikit-Learn to perform data imputation and feature scaling. Model performance was evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R^2. Variance Inflation Factor (VIF) analysis was also conducted to assess multicollinearity among predictor variables. The model with the highest R^2 and lowest prediction error is selected as the final model. Results are used to evaluate the extent to which tuition growth and household income explain increases in student loan debt over time.

## Self Assessment and Reflection
The project provided valuable experience in working through a complete data analytics and machine learning workflow. I successfully gathered data from multiple sources, cleaned and transformed the datasets, merged them into a unified dataset, performed exploratory data analysis, and implemented several machine learning models. The project demonstrated my ability to use Python libraries such as Pandas, Matplotlib, Seaborn, Scikit-Learn, and the FRED API to answer a real-world research question.

One of my greatest strengths during this project was data integration and problem solving. Acquiring data from different sources required learning how to access APIs, work with Excel files, and troubleshoot issues related to missing packages, API authentication, data formatting, and merging datasets. Resolving these challenges strengthened my understanding of the data preparation process and reinforced the importance of validating data before analysis.

The most significant challenge encountered was multicollinearity among the predictor variables. Since tuition costs, household income, and time all tend to increase together, the predictors exhibited high Variance Inflation Factor (VIF) values. This made it difficult to isolate the independent effect of each variable on student loan debt. To address this challenge, I evaluated Ridge Regression in addition to Linear Regression and Random Forest Regression. This experience reinforced the imoprtance of understanding not only predictive performance but also the assumptions and limitations of machine learning models.

Another limitation was the relatively small dataset after merging. Although tuition data was available from 1986 onward, the overlap among all datasets reduced the final sample size. This limited model complexity and reduced the amount of data available for training and testing. In future work, I would explore additional datasets, state-level data, and other economic indicators to improve robustness and provide more detailed insights.

Overall, this project enhanced my skills in data acquisition, data cleaning, exploratory data analysis, machine learning, model evaluation, and communicating analytical findings. It also demonstrated the importance of using data-driven approaches to investigate complex societal issues such as higher education affordability and student debt. I am confident that the techniques and lessons learned from this project will be applicable to future analytics and machine learning projects.

### Self Assessment
<!-- Replace the (...) with your score -->

| Category          | Score    |
| ----------------- | -------- |
| **Setup**         | 10 / 10 |
| **Execution**     | 20 / 20 |
| **Documentation** | 10 / 10 |
| **Presentation**  | 30 / 30 |
| **Total**         | 70 / 70 |

### Reflection
<!-- Edit the following section with your reflection -->

#### What went well?
Gathering data, cleaning and transformation, merging, exploratory data analysis.
#### What did not go well?
Multicollinearity in predictor variables and limited data after merge
#### What did you learn?
How merge datasets from different sources and how to use an API
#### What would you do differently next time?
Explore additional datasets, state-level data, and other economic indicators

---

## Getting Started
### Installing Dependencies

To ensure that you have all the dependencies installed, and that we can have a reproducible environment, we will be using `pipenv` to manage our dependencies. `pipenv` is a tool that allows us to create a virtual environment for our project, and install all the dependencies we need for our project. This ensures that we can have a reproducible environment, and that we can all run the same code.

```bash
pipenv install
```

This sets up a virtual environment for our project, and installs the following dependencies:

- `ipykernel`
- `jupyter`
- `notebook`
- `black`
  Throughout your analysis and development, you will need to install additional packages. You can can install any package you need using `pipenv install <package-name>`. For example, if you need to install `numpy`, you can do so by running:

```bash
pipenv install numpy
```

This will update update the `Pipfile` and `Pipfile.lock` files, and install the package in your virtual environment.

## Helpful Resources:
* [Markdown Syntax Cheatsheet](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
* [Dataset options](https://it4063c.github.io/guides/datasets)
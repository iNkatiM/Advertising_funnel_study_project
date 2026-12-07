# Advertising Funnel Analysis & Marketing Optimization 
## Project Overview
An end-to-end marketing analytics project focused on evaluating advertising channel perfomance, detecting suspicious user activity, analyzing customer conversion funnels and identifying opportunities for advertising budget optimization.

The protject was developed as part of a Data Analytics training program and covers the complete analytical workflow, from raw data interation to business recommendations.

## Business Objectives
* Integrate heterogeneous data sources into a unified analytical dataset.
* Detect suspicious user activity that may distort marketing perfomance metrics.
* Analyze customer behavior across the sales funnel.
* Evaluate the conversion rates and financial perfomance of advertising channels.
* Identify relationships between marketing and financial variables.
* Test statistical hypotheses and provide data-driven business recommendations.

## Data Overview
|Metric|Value|
|----|----|
|Original event records| 3,845,707|
|Cleaned event records| 986,701|
|Flagged suspicious events|2,859,006|
|Users associated with suspicious activity|0.82%|
|Traffic channels |8|
|Funnel stages |4|
|Original data sources |9|
|Data formats |CSV, XLSX, JSON|

## Dataset Structure
|Feature| Description|
|---|---|
|user_id| Unique user identifier|
|ad_channel|Traffic acquisition channel|
|funnel_stage|Customer journey stage|
|price|Advertising cost per recorded action|
|profit|Recirded profit associated with a purchase|
|os|User operating system|
|timestamp|Recorded event time|

## Funnel Structure
Interest -> Consideration -> Intent -> Purchase

## Analytical Workflow
The project consists of five inreconnected Jupyter Notebooks. Each notebook represents a separate stage of the analytical process.
1. Data Integration & Preparation

![Preparation](advertising_funnel.ipynb)
* Imported data from CSV, Excel, JSON files.
* Standadized column names and dataset structures.
* Combined data from eight traffic channels.
* Integrated advertising cost information.
* Created a unified analytical dataset contraining over 3.8 million records.
Output: advertising_funnel.csv
2. Data Cleaning & Anomaly Detection

![Cleaning](advertising_funnel_cleaning.ipynb)
* Asessed missing values and categorical variables.
* Standardized text values.
* Analyzed the distribution of simultaneours user actions.
* Implemented rule-based detection of suspicious activity.
* Flagged user-timestamp combinations containing at least 499 simultaneous actions.
* Separated suspicious events from the analytical dataset.

The detection rule flagged approximately 74.34% of all recorded events, associated with approximately 0.82% of unique users.

Outputs: advertising_funnel_clean.csv; fraud_data.csv

3. Exploratory Data Analysis & Visualization

![EDA](Visualisations.ipynb)

* Analyzed the distribution of susplicious activity acroos funnel stages.
* Constructed conversion funnels for eight traffic channels.
* Calculated purchase conversion metrics.
* Compared advertising costs and recorded profits.
* Calculated channel-level financial contribution.
* Analyzed operating system distribution across advertising channels.

 4. Correlation & Factor Analysis
 5. 
![Correlation](Correlations.ipynb)

* Applied categorical and ordinal encoding.
* Constructed a Pearson correaltion matrix.
* Conducted Barlett's test of spheriicity.
* Evaluated eigenvalues using a scree plot.
* Performed exploratory factor analysis with Varimax rotation.
* Identified two exploratory factors pprimarily associated with funnel progression and advertising price.

The factor analysis was exploratory and requires futher validation.

5. Statistical Hypothesis Testing.

![Hypothesis](Hypothesis.ipynb)

* Compared organic and advertising traffic.
* Calculated stage-level convertion ratios.
* Applied two-proportion Z-test.
*  Evaluated statistical differences between traffic groups.
*  Compared purchase conversion across individual channels.
*  Formulated hypotheses for future marketing experiments.

## Key Findings

Suspicious Activity Detection
* Approximately 74.34% of origina; events were flagged by the anomaly detection rule.
* Only approximately 0.82% of unique users were associated with flagged activity.
* Approximately 91.95% of suspicious event occurred at the Interest stage.
* The remaining 8.05% occured at the Intent stage.

These findings highlight the imporatnce of data quality assessment before evaluating marketing perfomance.

## Adverising Channel Perfomance
|Channel|Interest users|Purchase users|Purchase conversion|
|-----|-----|-----|-----|
|Search|224,667|3090|1.375%|
|Other|3,216|43|1.337%|
|Banner|92,003|688|0.748%|
|Organic|78,706|542|0.689%|
|Partner|66,234|450|0.679%|
|Rich|8,922|22|0.247%|
|Native|19,381|37|0.191%|
|Video|97,960|5|0.005%|

Purchase converion is calculated as the number of unique users recorded at the Purchase stage divided by the number recorded at the Interest stage within each channel.

Search demonstrated the strongest combination of purchase volume and conversion perfomance, while Video generated substantial initial engagement but very few purcahses.

## Financial Performance

|Channel|Advertising cost|Recorded profit|Profit minus advertising cost|
|-----|-----|-----|-----|
|Search|584,314.50|2,112,193|1,527,878.50|
|Banner|73,928.50|497,881|423,952.50|
|Organic|0|367,094|367,094|
|Other|Unknown|28,354|Unknown|
|Partner|95,825|445,411|349,586|
|Rich|37,097.50|33,511|-3,586.50|
|Native|64,854|37,355|-27,499|
|Video|119,177.25|4,582|-114,595.25|

Financial values are presented in the original dataset units.

Search generated the highest observed financial contribution, while Video demonstrated the largest negative contribution.

## Business Recommendations

* Consider reallocating part of the Video advertising budget toward Search.
* Investigate audience targeting and advertising content within low-perfoming channels.
* Analyze potential friction between the Intent and Purchase activity.
* Conduct controlled experiments before implementing major budget reallocations.
* Investigate whether improvements to the checkout or subscription process could increase purchase conversion.

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Statsmodels
* Scikit-learn
* Factor Analyzer
* Jupyter Notebook

## Requirements

Install the required dependencies using: pip install -r requirements.txt

## Limitations

* Suspicious activity is identified using a heuristic threshold rather than independently verified fraud labels.
* Funnel metrics represent aggregated unique-user counts at each stage rather thatn verified sequential customer journeys.
* Missing advertising costs prevent a complete financial evaluation of the Other channel.
* Correlations between numerically encoded nominal categories should be interpreted with caution.
* Statistical associations do not establish causal relationships.
* The proposed marketing recommendations have not been valdated through controlled business experiments.

## Author

**Nikita Manukovskiy**

Data Analyst | Marketing Analytics | Statistical Analytics

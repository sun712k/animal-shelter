# Predictive Analytics for Animal Care: Factors Influencing Shelter Cat Adoption

### Overview
Approximately 3.4 million cats enter animal shelters in the US each year, and only around one third are fortunate to find new homes through adoption. This project aims to conduct Exploratory Data Analysis (EDA) on data from an animal shelter and create a binary classification model predicting cat adoption. The goal is to identify factors influencing adoption and predict cat's adoption, thereby improving care and support for the animal. A final model, a voting classifier, achieved a 77% accuracy and 81% of F1 score for adoption prediction.

### Data Understanding 
The project utilizes shelter animals' [intake](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Intakes/wter-evkm) and [outcome](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Outcomes/9t4d-g238) datasets collected by the Austin Animal Shelter in Texas, focusing exclusively on data for cats from 2020 to 2023. Combining these two datasets requires extensive data cleaning and feature engineering due to multiple intake and outcome records for some cats, as well as discrepancies in values such as 'intake condition' and 'intake age'. For example, a cat listed as being in 'Aged' condition is recorded as being '2 days' old.

The dataset contains general information about cats, including intake date and condition, sex, breed, and color, as well as outcome data. However, it lacks information related to a cat's personality and social interaction level, which could have been useful for predicting adoption, as these factors are important for people to form the right connection with a cat.

<img width="500" alt="image" src="https://github.com/sun712k/animal-shelter/assets/120434553/256d0acb-936c-487b-bc73-df85014ad560">
<img width="700" alt="image" src="https://github.com/sun712k/animal-shelter/assets/120434553/65774a60-cb44-49f2-a022-556175db509f">

### Modeling and Evaluation
Several models were experimented with, including Logistic Regression (as the base model), Random Forest, Xtreme Gradient Boosting, and VotingClassifier. The VotingClassifier emerged as the best model, achieving an accuracy of 78% and an F1 score of 81%. The below plot shows that a cat's age at intake and the duration of their stay in the shelter are the top two most important factors influencing adoption.

<img width="600" alt="image" src="https://github.com/sun712k/animal-shelter/assets/120434553/3bd0be4a-cebd-41db-aced-f5174ffbc5c2">

### Conclusion
Factors such as a cat's age, intake type, and sex emerged as crucial determinants shaping the likelihood of a cat being successfully adopted. It is advisable for shelters to launch seasonal adoption campaigns during peak adoption periods from April to August. Additionally, shelters can consider targeted interventions to enhance adoption prospects for specific groups, such as mature and senior cats.

To improve prediction accuracy, additional features might be needed, such as a cat's personality type, social interaction level, adopter's age, sex, and social media exposure.

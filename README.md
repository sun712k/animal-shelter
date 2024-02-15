# From Stray to Stay: Predicting Adoption for Shelter Cats

### Project Overview
=> Approximately 3.4 million cats enter animal shelters in the US each year and only around one third are fortunate to find new homes through adoption. This project is to conduct EDA on data of an animal shelter and create a binary classification model predicting cat adoption so that we can identify factors influencing adoption, improving care and support for.  A final model, voting classifier, achieved an 77% accuracy and f1 score for adoption prediction.


•	Business Understanding 
o	You should have a section that showcases the stakeholder(s) and the business problem you tried to solve. Feel free to add citations of research you did on your business problem here as well. 

•	Data Understanding 
o	Explain what data you used in your analysis, the timeframe of the data, and any data limitations. This is also a good section to add visualizations of your exploratory data analysis. 

=> The project uses 'intake' and 'outcome' datasets collected by Austin Animal Shelter in Texas, and extract information of cats from 2020 to 2023.
- This project went through extensive data cleaning and feature engineering due to combining two datasets. ***=> multiple rows with the same animal IDs This issue arises due to the presence of multiple reintake and outcome records for certain animals.***
- There are many discrepancy in categories 'intake condition' and 'intake age'. for example, a cat in 'Aged' condition is recorded to be '2 days' old. 
- 
•	Modeling and Evaluation 
o	This section should detail what models you used and the corresponding evaluation metrics. 

•	Conclusion
o	In the conclusion section explain the recommendations you have in solving the business problem and highlight any future steps you will take to expand on your project, 




### Data Source
Utilized datasets from the Austin, Texas animal shelter:
- [Intake Data](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Intakes/wter-evkm)
- [Outcome Data](https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Outcomes/9t4d-g238)

### Conclusion
The models, particularly the final voting classifier, achieved an 81~82% f1 score for adoption prediction. Key insights include the importance of cat characteristics like age, intake type, and sex in determining adoption success.

### Recommendations
- **Targeted Interventions:** Implement strategies to enhance adoption prospects for specific groups, e.g., mature and senior cats.
- **Seasonal Adoption Campaigns:** Launch targeted campaigns during peak adoption periods from April to August.

### Next Steps
- **Expanded Feature Collection:** Gather additional factors like adopter's age, sex, and social media exposure for deeper insights.
- **Adoption Duration Analysis:** Predict adoption duration, considering preferences for certain breeds and colors.

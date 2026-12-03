# Global Layoffs on Power_bi
Power BI dashboard visualizing global layoffs from March 2020 to March 2023. Follow-up to my SQL layoffs analysis.

![Global Layoffs Dashboard](images/dashboard_overview.png)

The Power BI file is in this repo. Open it with Power BI Desktop (free) to explore the dashboard yourself.

[Download global_layoffs_dashboard.pbix](https://github.com/shazlanamirul8/global_layoffs_power_bi/raw/main/Global%20Layoffs%20Dashboard.pbix)

## About This Project

I already explored this dataset in SQL, so this time I used Power BI to turn the same data into a dashboard that is easy to read at a glance. The SQL project is here: [World_Layoffs_Dataset](https://github.com/shazlanamirul8/World_Layoffs_Dataset)

The data covers global layoffs from March 2020 to March 2023, from the start of covid to the tech layoffs that followed. The dashboard shows which companies, industries and countries had the most layoffs, and how layoffs changed month by month.

## Key Insights

1. There were 384K layoffs in total. The average was 237 people per layoff event.
2. The peak was January 2023 at around 85K. November 2022 was also high at about 53K, so the end of 2022 and the start of 2023 was the worst period. Covid had its own spike in April 2020 at around 27K. After that, 2021 was quiet as the line chart look steady without any spike.

   ![Global Layoffs Dashboard](images/month_most_employee.png)
   
3. The United States had 257K layoffs, which is about 67% of the total. India was next at 36K, then the Netherlands at 17K.

   ![Global Layoffs Dashboard](images/most_country.png)

4. Amazon had the most layoffs at 18.2K, followed by Google at 12K and Meta at 11K.

   ![most company](images/most_company.png)
   
6. Consumer and Retail were the top industries at 45K and 44K.

   ![most industry](images/most_industry.png)
   
Note: Be careful when comparing years. The data starts in March 2020 and ends in March 2023, so 2020 and 2023 are not full years. The 2023 number (126K) comes from only three months.

## Recommendations

1. Companies should hire slowly after a boom. My reading is that many companies hired a lot during covid, then had to cut staff when growth slowed. Layoffs were low in 2021 and jumped from November 2022 to January 2023, so hiring in steps could help avoid big cuts later.
2. Employees should expect cuts at the end of the year. The two biggest months, November 2022 and January 2023, are when budgets get reviewed. Keeping your CV and savings ready around this time is a good idea.
3. Don't depend on one market. The United States had about 67% of all layoffs, so people working in US tech or consumer roles are more exposed. Skills that work in other countries give more options.
4. Big companies are not safe. Amazon, Google and Meta lead the company list, so a famous name doesn't mean a secure job.
5. Consumer and Retail need a backup plan. They had the most layoffs by industry, which fits the idea that cuts hit hardest where spending slows down.

## Data Preparation

After loading the clean data into Power BI, I created these columns from the date column so I could build the timeline:

1. Year
2. Month Num
3. Month Name (sorted by Month Num so the months show in the right order)
4. Year Month (sorted by Year Month Sort so the timeline runs from Mar 2020 to Mar 2023)
5. Year Month Sort

![create column](images/create_column.png)


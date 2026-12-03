# Global Layoffs on Power_bi
Power BI dashboard visualizing global layoffs from March 2020 to March 2023. Follow-up to my SQL layoffs analysis.

![Global Layoffs Dashboard](images/dashboard_overview.png)

The Power BI file is in this repo. Open it with Power BI Desktop (free) to explore the dashboard yourself.

[Download Global Layoffs Dashboard.pbix](global_layoff_dashboard.pbix)

The raw dataset is also here, if you want to check the data or try cleaning it yourself.

[Download Global Layoffs Raw_Data.csv](global_layoff.csv)

## About This Project

I already explored this dataset in SQL, so this time I used Power BI to turn the same data into a dashboard that is easy to read at a glance. The SQL project is here: [World_Layoffs_Dataset](https://github.com/shazlanamirul8/World_Layoffs_Dataset)

The data covers global layoffs from March 2020 to March 2023, from the start of covid to the tech layoffs that followed. The dashboard shows which companies, industries and countries had the most layoffs, and how layoffs changed month by month.

## Data Cleaning

Before building the dashboard I cleaned the data in Power Query. I removed duplicates, fixed the date format, handled blanks, removed rows with 0 layoffs, and created the date columns I needed for the timeline.

The full steps with screenshots are here: [Data Cleaning and Preparation](Data%20Cleaning.md)

## Key Insights

1. There were 384K layoffs in total. The average was 237 people per layoff event.
2. The peak was January 2023 at around 85K. November 2022 was also high at about 53K, so the end of 2022 and the start of 2023 was the worst period. Covid had its own spike in April 2020 at around 27K. After that, 2021 was quiet because the line chart stays flat without any big spike.

   ![layoffs by month](images/month_most_employee.png)

3. The United States had 257K layoffs, which is about 67% of the total. India was next at 36K, then the Netherlands at 17K.

   ![most country](images/most_country.png)

4. Amazon had the most layoffs at 18.2K, followed by Google at 12K and Meta at 11K. Phillips, Microsoft and Salesforce have around 10K employees affected.

   ![most company](images/most_company.png)

5. Consumer and Retail were the top industries at 45K and 44K. This makes sense due to top companies such as Amazon, Meta and Google which contributed the most are from these two industries.

   ![most industry](images/most_industry.png)

Note: Be careful when comparing years. The data starts in March 2020 and ends in March 2023, so 2020 and 2023 are not full years. The 2023 number (126K) comes from only three months.

## Recommendations

1. Companies should hire slowly after a boom. My reading is that many companies hired a lot during covid, then had to cut staff when growth slowed. Layoffs were low in 2021 and jumped from November 2022 to January 2023, so hiring in steps could help avoid big cuts later.
2. Employees should keep their CV and savings ready. The two biggest months in this data, November 2022 and January 2023, are close to year end, when budgets often get reviewed. I only have one year-end to look at, so I can't say this repeats every year.
3. Don't depend on one market. The United States had about 67% of all layoffs, so people working in US tech or consumer roles are more exposed. Skills that work in other countries give more options.
4. Big companies are not safe. Amazon, Google and Meta lead the company list, so a famous name doesn't mean a secure job.
5. Consumer and Retail need a backup plan. They had the most layoffs by industry, which fits the idea that cuts hit hardest where spending slows down.

## Tools Used

1. SQL (previous project)
2. Power BI
3. Power Query
4. DAX

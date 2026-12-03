# Data Preparation and Data Cleaning

## Data Preparation

After loading the clean data into Power BI, I created these columns from the date column so I could build the timeline:

1. Year
2. Month Num
3. Month Name (sorted by Month Num so the months show in the right order)
4. Year Month (sorted by Year Month Sort so the timeline runs from Mar 2020 to Mar 2023)
5. Year Month Sort

![create column](images/create_column.png)

## Data Cleaning

Before building the dashboard I cleaned the data in Power Query. These are the steps I did.

### 1. Removed duplicate rows

![remove duplicates](images/Remove%20duplicates.png)

There are a few companies with the exact same location, industry and the rest of the columns. This indicates that the dataset has duplicates, so I removed them.

### 2. Fixed the date column

A few rows showed errors when I changed the type to date.

![date_error](images/date_error.png)

The dates are month-day-year, but Power BI was reading them as day-month-year. I changed the type using the English (United States) locale and the errors went away.

![date_error_fixed](images/date_error_fixed.png)

### 3. Handled blanks

One row had no industry, so I put it under "Other".

![blank_check](images/blank_check.png)

### 4. Used Trim and Clean

I used this on the company, location, industry and country columns, just to remove extra spaces and hidden characters.

![clean_trim](images/clean_trim.png)

### 5. Removed rows with 0 layoffs

Some of them also showed 100% of staff laid off, so the 0 clearly meant the number was unknown. This looks like bad data, so I removed these rows and focused only on companies that have a recorded number of layoffs. This also fixed the average, because the zeros were pulling it down.

![remove_zero](images/remove_zero.png)

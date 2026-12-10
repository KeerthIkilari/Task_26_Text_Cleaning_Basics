Task 26 – Text Cleaning Basics

Project Overview

This project demonstrates basic text cleaning techniques using Python and Pandas.

Dataset

The dataset contains:

- Name
- City
- 5 records

Objectives

- Load CSV data using Pandas.
- Inspect text columns.
- Remove leading and trailing spaces.
- Standardize internal whitespace.
- Check missing values.
- Remove duplicate records.

Technologies Used

- Python
- Pandas
- Google Colab
- CSV

Python Code

import pandas as pd

df = pd.read_csv("Task_26_Text_Cleaning_Basics.csv")

for col in ["Name", "City"]:
    df[col] = (
        df[col].astype("string")
        .str.strip()
        .str.replace(r"\s+", " ", regex=True)
    )

df = df.drop_duplicates()

print(df)

df.to_csv("cleaned_text_data.csv", index=False)

Results

- Total records: 5
- Total columns: 2
- Missing values: 0
- Duplicate rows: 0
- Leading/trailing spaces: 0

Conclusion

Successfully explored basic text cleaning techniques using Python and Pandas. The dataset was inspected and found to be already clean.

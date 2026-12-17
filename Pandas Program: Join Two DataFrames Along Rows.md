# Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

import pandas as pd

# Create the first DataFrame
student_data1 = {
    'Name': ['Arun', 'Bala', 'Charan'],
    'Age': [20, 21, 19],
    'Marks': [85, 90, 88]
}

df1 = pd.DataFrame(student_data1)

# Create the second DataFrame
student_data2 = {
    'Name': ['Deepa', 'Ezhil', 'Farah'],
    'Age': [20, 19, 21],
    'Marks': [92, 87, 95]
}

df2 = pd.DataFrame(student_data2)

# Join two DataFrames row-wise
new_df = pd.concat([df1, df2], axis=0, ignore_index=True)

# Display the combined DataFrame
print(new_df)

## Output

     Name  Age  Marks
0    Arun   20     85
1    Bala   21     90
2  Charan   19     88
3   Deepa   20     92
4   Ezhil   19     87
5   Farah   21     95

## Result
Thus, the Python program using Pandas to join two DataFrames along rows using pd.concat() with axis=0 was executed successfully, and the combined data was stored in a new DataFrame named new_df.

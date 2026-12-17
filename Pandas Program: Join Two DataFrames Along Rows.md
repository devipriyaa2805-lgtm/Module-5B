# Pandas Program: Join Two DataFrames Along Rows

## 🎯 Aim

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

## 🧠 Algorithm

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

## 💻 Program
    import pandas as pd

    student_data1 = {
        'student_id': ['S1', 'S2', 'S3', 'S4'],
        'name': ['Danni', 'Ravi', 'Vicky', 'Sachi'],
        'marks': [200, 210, 190, 222]
    }

    student_data2 = {
        'student_id': ['S5', 'S6', 'S7', 'S8'],
        'name': ['Ice', 'Rini', 'John', 'Mike'],
        'marks': [199, 201, 205, 198]
    }

    df1 = pd.DataFrame(student_data1)
    df2 = pd.DataFrame(student_data2)

    new_df = pd.concat([df1, df2], axis=0)

    print(new_df)

## 📤 Output
      student_id   name  marks
    0         S1  Danni    200
    1         S2   Ravi    210
    2         S3  Vicky    190
    3         S4  Sachi    222
    0         S5    Ice    199
    1         S6   Rini    201
    2         S7   John    205
    3         S8   Mike    198

## ✅ Result
Thus, the Pandas program to join two DataFrames row-wise using `pd.concat()` was executed successfully.

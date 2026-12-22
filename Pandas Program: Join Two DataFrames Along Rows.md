# 🧪 Pandas Program: Join Two DataFrames Along Rows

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
```

import pandas as pd

# Create the first DataFrame
student_data1 = {
    'Name': ['Anu', 'Bala', 'Charan'],
    'Age': [20, 21, 22],
    'Marks': [85, 90, 88]
}

df1 = pd.DataFrame(student_data1)

# Create the second DataFrame
student_data2 = {
    'Name': ['Divya', 'Esha', 'Farhan'],
    'Age': [19, 20, 21],
    'Marks': [92, 87, 95]
}

df2 = pd.DataFrame(student_data2)

# Join DataFrames row-wise
new_df = pd.concat([df1, df2], axis=0)

# Display the combined DataFrame
print("Combined DataFrame:")
print(new_df)
```
## Output
<img width="386" height="298" alt="image" src="https://github.com/user-attachments/assets/5b90a743-9521-4ca4-a0eb-c047550362ea" />

## Result
Thus, the Pandas program to join two DataFrames along rows using pd.concat() with axis=0 was executed successfully.



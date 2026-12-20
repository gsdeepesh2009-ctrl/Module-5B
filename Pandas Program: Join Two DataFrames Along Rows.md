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

student_data1 = {
    "student_id": [1, 2],
    "name": ["Ava", "Noah"],
    "score": [85, 92]
}

student_data2 = {
    "student_id": [3, 4],
    "name": ["Mia", "Leo"],
    "score": [78, 88]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

combined_df = pd.concat([df1, df2], axis=0, ignore_index=True)

print(combined_df)
```
## Output
```
   student_id  name  score
0           1   Ava     85
1           2  Noah     92
2           3   Mia     78
3           4   Leo     88
```
## Result
The program combines the two DataFrames row-wise into a new DataFrame using pd.concat().

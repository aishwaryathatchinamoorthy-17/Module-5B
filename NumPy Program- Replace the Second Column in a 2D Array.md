# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np 

x=eval(input()) 

y=eval(input()) 

l1=np.array(x) 

l2=np.array(y) 

print(np.where(l1>l2)) 

print(np.where(l1==l2)
```

## Output

<img width="726" height="194" alt="image" src="https://github.com/user-attachments/assets/fc0b470e-9e95-4986-aad4-d7d19b0b1ae9" />


## Result
Thus the python program for element wise comparison between two numpy array has been implemented and executed successfully.

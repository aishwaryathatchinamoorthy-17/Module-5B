# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np  

a=np.array(eval(input())) 

b=np.array(eval(input())) 

print("Printing Original array") 

print(a) 

print("Array after deleting column 2 on axis 1") 

c=np.delete(a,1,axis=1)  

print(c) 

print("Array after inserting column 2 on axis 1") 

print(np.insert(c,1,b,axis=1))
```

## Output

<img width="858" height="248" alt="image" src="https://github.com/user-attachments/assets/a027e4b2-75b5-4b36-aef1-a0fe24b1fc7f" />

## Result
Thus the python program for replacing column in numpy has been implemented and executed successfully.

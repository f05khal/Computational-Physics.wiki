**LAB 1:**

**# Goals:**

1-The goal of this lab is to reinforce the concepts of the python programming language. It was to also revisit python such as syntax, markings and printing formats etc. 

**## Overview:**

Beginning with the syntax of python which helps to form a readable and easy to understand code. This includes variables, operators, data types and expressions. 

```python
myage = 50 # Or fill in your age here
print("My age is {myage}")
```

**### Formatted Printing**

This is not correctly formatted so we added f in the print statement 
```python
myage = 21 # Or fill in your age here
print(f"My age is {myage}")
```
f in the print command helps in inline substitution which enhances the readability and make it more structured

2- moving forward, markdowns helps to create the headings, lists and tables etc. for example we create headings by placing #(pound key) before the phrase. When you place *(asterisk) before and after the phrase it is italicized.  
```python
*Fasiha* **Fasiha** ***Fasiha***
```

These markdowns results in the changes in the format of  word or phrase

Fasiha Fasiha Fasiha

3- Formatted printers are used to change the appearance of the output of the string which enhances the formatting of the code and makes it concise.
```python 
print(f"my ratio = {myratio}")
```
In this statement the f-strings allows to include the expression inside the curly brace while running the code and getting the answer
y ratio = 3.33

4- loops are used for doing repetitive tasks to reduce the time for doing the task manually. The two famous loops are for loop and while loop. For loop is generally used to iterate the lists, tuples and dictionaries whereas, while loop works as long as the specific condition is met.
```python 
num=0
while num<=10:
   print(num)
   num+=2
for num in range(0,12,2):
 print(num)
```
Both loops are doing the same function in a different way.

5- conditionals are basically code structures that execute the code when they meet the requirements. These conditionals include if, else, elif etc. 
    # Test whether or not 18/2 is the same as 36/4
```python
result1 = 18 / 2
result2 = 36 / 4
if result1 == result2:
   print("18 divided by 2 is same as 36 divided by 4.")
else:
   print("18 divided by 2 is not same as 36 divided by 4.")
```

18 divided by 2 is the same as 36 divided by 4.
In this situation if statement is executed only if the condition is true; whereas else statement executes if the condition is false.

6-functions are the reusable part of the block beneath the definition of the function. Functions break the code into segments and make it well maintained. Lastly, basic plotting is done by importing the matplot library and arranging the data to be plotted then making it more structured by adding x and y labels and title of the graphs. 


![image](https://github.com/user-attachments/assets/419814b8-fcd9-41ed-b175-286c8c90f4fd)


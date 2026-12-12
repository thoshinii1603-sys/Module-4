# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
with open("story.txt", "w") as file:
    file.write("The sun is shining.\n")
    file.write("Hello everyone.\n")
    file.write("Today is Monday.\n")
    file.write("Python is easy.\n")

count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print(count)
```
## Output
<img width="248" height="75" alt="{2F444065-8900-446C-A771-F242A0167FC5}" src="https://github.com/user-attachments/assets/f79ac64a-354e-4873-bb5d-84b5de519384" />

## Result
Thus, the Python program to count the number of lines that do not start with the letter 'T' using file handling was executed successfully.

# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="792" height="337" alt="Screenshot 2026-12-12 231502" src="https://github.com/user-attachments/assets/6cd2e046-27bf-463f-994a-3e55d06ef4f0" />

## Output
<img width="733" height="75" alt="Screenshot 2026-12-12 231507" src="https://github.com/user-attachments/assets/86e23dd2-9f6d-480b-8be0-c9e4164e1234" />

## Result
Thus, the Python program to filter out and return all elements from a list that do not contain the letter 'e' using regular expressions has been written, executed successfully, and the output was verified.

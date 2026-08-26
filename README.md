Add Binary

📌 Problem

Given two binary strings "a" and "b", return their sum as a binary string.

💡 Example

Input:
a = "11"
b = "1"

Output:
"100"

Another example:

Input:
a = "1010"
b = "1011"

Output:
"10101"

💻 Language

Java

📂 File

"AddBinary.java"

🧠 Approach

1. Start from the last character of both strings.
2. Add the binary digits and the carry.
3. Store "sum % 2" as the current binary digit.
4. Calculate the new carry using "sum / 2".
5. Continue until both strings and the carry are processed.
6. Reverse the result and return it.

⏱️ Complexity

- Time Complexity: O(n + m)
- Space Complexity: O(n + m)

🎯 Goal

To practice strings, loops, binary addition, and carry handling in Java.

👨‍💻 Author

K. LeelaSri# Add-Binary
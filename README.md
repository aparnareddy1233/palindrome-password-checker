#  Palindrome-based Password Strength Checker

This project checks **password strength** using **Manacher’s Algorithm**.  
If a password contains a **long palindrome substring**, it is considered weak.  
This helps to avoid guessable or patterned passwords.

---

## Features
- Detects the **longest palindromic substring** in a password
- Classifies password strength:
  - **Weak ** → palindrome length > 6  
  - **Medium ** → palindrome length between 3 and 6  
  - **Strong ** → palindrome length < 3  

---

## 🛠 How it Works
1. User enters a password  
2. Manacher’s Algorithm finds the longest palindromic substring in it  
3. Password is classified based on palindrome length  

---

##  Project Structure

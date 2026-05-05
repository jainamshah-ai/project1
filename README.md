# Interactive Personal Data Collector

## 📌 Overview

This is a simple Python program that collects basic personal information from the user and displays it in a structured way. It also calculates the user's approximate birth year based on their age.

## 🚀 Features

* Collects user input:

  * Name
  * Age
  * Height
  * Favorite number
* Displays:

  * Data type and memory ID of each input
* Calculates:

  * Approximate birth year
* Provides a simple interactive console experience

## 🛠️ Requirements

* Python 3.x

## ▶️ How to Run

1. Make sure Python is installed on your system.
2. Download or copy the script (`project1.py`).
3. Open a terminal or command prompt.
4. Run the program using:

   ```bash
   python project1.py
   ```

## 💡 Example Output

```
welcome to the interactive personal data collector!
please enter your name:- John
please enter your age:- 20
please enter your height:- 5.9
please enter your favourate number:- 7

thank you! Here is the information we collected:
<class 'str'> 140234234
<class 'int'> 140234567
<class 'float'> 140234890
<class 'int'> 140234321

your birth year is approximately:
2006

based on your age of 20
thank you for using the personal data collector. Goodbye!
```

## ⚠️ Notes

* The birth year is calculated using the formula:

  ```
  birth year = 2026 - age
  ```

  So it may not be exact depending on whether the user has had their birthday this year.
* Input validation is not implemented, so incorrect input types may cause errors.

## 📈 Possible Improvements

* Add input validation (e.g., prevent negative age)
* Use the current year dynamically instead of a fixed value
* Store data in a file (CSV or JSON)
* Improve user interface

## 👨‍💻 Author

Your Name

---

Enjoy coding! 🎉

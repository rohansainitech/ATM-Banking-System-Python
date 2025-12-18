# ATM Banking System using Python

## Description
This is a simple ATM Banking System built using Python.
The project uses a JSON file to store account details and allows
users to withdraw money after verifying all credentials.

## Features
- Reads account data from JSON file
- Verifies account number, ATM PIN, account type, and mobile number
- Stops transaction immediately if any credential is wrong
- Allows withdrawal only if balance is sufficient
- Updates remaining balance back to JSON file

## Technologies Used
- Python
- JSON
- File Handling

## How to Run
1. Clone the repository
2. Make sure `rohan.json` and `ATM.ipynb` are in the same folder
3. Run the program:
   ```bash
   python ATM.ipynb

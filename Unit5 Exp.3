#include <iostream>
#include <string>
#include <exception>
using namespace std;

// Custom exception classes
class NegativeBalanceException : public exception {
public:
    const char* what() const noexcept override {
        return "Error: Balance cannot be negative!";
    }
};

class InsufficientFundsException : public exception {
public:
    const char* what() const noexcept override {
        return "Error: Insufficient funds for withdrawal!";
    }
};

class InvalidAmountException : public exception {
public:
    const char* what() const noexcept override {
        return "Error: Invalid amount! Amount must be positive.";
    }
};

class DivideByZeroException : public exception {
public:
    const char* what() const noexcept override {
        return "Error: Division by zero is not allowed!";
    }
};

// Bank Account class with exception handling
class BankAccount {
private:
    string accountHolder;
    int accountNumber;
    double balance;
    
public:
    BankAccount(string holder, int number, double initialBalance) {
        accountHolder = holder;
        accountNumber = number;
        
        if (initialBalance < 0) {
            throw NegativeBalanceException();
        }
        balance = initialBalance;
    }
    
    void deposit(double amount) {
        if (amount <= 0) {
            throw InvalidAmountException();
        }
        balance += amount;
        cout << "Deposited: " << amount << ". New balance: " << balance << endl;
    }
    
    void withdraw(double amount) {
        if (amount <= 0) {
            throw InvalidAmountException();
        }
        if (amount > balance) {
            throw InsufficientFundsException();
        }
        balance -= amount;
        cout << "Withdrawn: " << amount << ". Remaining balance: " << balance << endl;
    }
    
    double getBalance() {
        return balance;
    }
    
    void displayAccount() {
        cout << "Account Holder: " << accountHolder << endl;
        cout << "Account Number: " << accountNumber << endl;
        cout << "Balance: " << balance << endl;
    }
};

// Function to demonstrate division with exception handling
double divideNumbers(double numerator, double denominator) {
    if (denominator == 0) {
        throw DivideByZeroException();
    }
    return numerator / denominator;
}

// Function to demonstrate multiple exception handling
void processBankTransaction(BankAccount &account, double amount, int transactionType) {
    try {
        if (transactionType == 1) {
            cout << "\nProcessing Deposit..." << endl;
            account.deposit(amount);
        } else if (transactionType == 2) {
            cout << "\nProcessing Withdrawal..." << endl;
            account.withdraw(amount);
        } else {
            cout << "\nInvalid transaction type!" << endl;
        }
    } catch (const InvalidAmountException &e) {
        cerr << "Amount Error: " << e.what() << endl;
    } catch (const InsufficientFundsException &e) {
        cerr << "Funds Error: " << e.what() << endl;
    } catch (const NegativeBalanceException &e) {
        cerr << "Balance Error: " << e.what() << endl;
    } catch (const exception &e) {
        cerr << "Unexpected error: " << e.what() << endl;
    }
}

int main() {
    cout << "===== Exception Handling Demonstration =====" << endl;
    
    // 1. Division by zero
    cout << "\n--- Division by Zero ---" << endl;
    try {
        cout << "10 / 2 = " << divideNumbers(10, 2) << endl;
        cout << "10 / 0 = ";
        cout << divideNumbers(10, 0) << endl;
    } catch (const DivideByZeroException &e) {
        cerr << "Division Error: " << e.what() << endl;
    }
    
    // 2. Bank Account - Multiple exceptions
    cout << "\n--- Bank Account - Multiple Exceptions ---" << endl;
    
    try {
        // Create account with valid balance
        BankAccount account1("John Doe", 1001, 1000);
        account1.displayAccount();
        
        // Test valid deposit
        account1.deposit(500);
        
        // Test invalid withdrawal (insufficient funds)
        account1.withdraw(2000);
        
    } catch (const InsufficientFundsException &e) {
        cerr << "Transaction Error: " << e.what() << endl;
    } catch (const NegativeBalanceException &e) {
        cerr << "Account Creation Error: " << e.what() << endl;
    } catch (const InvalidAmountException &e) {
        cerr << "Amount Error: " << e.what() << endl;
    } catch (const exception &e) {
        cerr << "Unexpected error: " << e.what() << endl;
    }
    
    // 3. Multiple catch blocks
    cout << "\n--- Multiple Catch Blocks ---" << endl;
    try {
        // Invalid deposit amount
        BankAccount account2("Jane Smith", 1002, 500);
        account2.deposit(-100);
        
    } catch (const InvalidAmountException &e) {
        cerr << "Error: " << e.what() << endl;
    } catch (const NegativeBalanceException &e) {
        cerr << "Error: " << e.what() << endl;
    } catch (const exception &e) {
        cerr << "Error: " << e.what() << endl;
    }
    
    // 4. Complete transaction processing with multiple exceptions
    cout << "\n--- Complete Transaction Processing ---" << endl;
    try {
        BankAccount account3("Alice Johnson", 1003, 2000);
        account3.displayAccount();
        
        // Process multiple transactions
        processBankTransaction(account3, 500, 1);  // Deposit
        processBankTransaction(account3, 3000, 2); // Withdrawal (may fail)
        processBankTransaction(account3, -100, 1); // Invalid deposit
        
    } catch (const exception &e) {
        cerr << "Fatal error: " << e.what() << endl;
    }
    
    // 5. User input example with exception handling
    cout << "\n--- User Input Example ---" << endl;
    try {
        double num, den;
        cout << "Enter numerator: ";
        cin >> num;
        cout << "Enter denominator: ";
        cin >> den;
        
        double result = divideNumbers(num, den);
        cout << num << " / " << den << " = " << result << endl;
        
    } catch (const DivideByZeroException &e) {
        cerr << "Error: " << e.what() << endl;
    }
    
    return 0;
}

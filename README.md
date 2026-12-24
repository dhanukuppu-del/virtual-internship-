
#include <iostream>
#include <limits>
#include <iomanip>
using namespace std;

// Function for addition
double add(double a, double b) {
    return a + b;
}

// Function for subtraction
double subtract(double a, double b) {
    return a - b;
}

// Function for multiplication
double multiply(double a, double b) {
    return a * b;
}

// Function for division
double divide(double a, double b) {
    return a / b;
}

int main() {
    int choice;
    double num1, num2, result;

    cout << fixed << setprecision(2);

    while (true) {
        cout << "\n===== BASIC CALCULATOR =====\n";
        cout << "1. Addition\n";
        cout << "2. Subtraction\n";
        cout << "3. Multiplication\n";
        cout << "4. Division\n";
        cout << "5. Exit\n";

        cout << "Enter your choice: ";

        if (!(cin >> choice)) {
            if (cin.eof()) {
                cout << "\nInput ended. Exiting calculator.\n";
                break;
            }

            cout << "Invalid input! Please enter a number.\n";
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            continue;
        }

        if (choice == 5) {
            cout << "Thank you for using the calculator!\n";
            break;
        }

        if (choice < 1 || choice > 5) {
            cout << "Invalid choice! Please select between 1 and 5.\n";
            continue;
        }

        cout << "Enter first number: ";
        if (!(cin >> num1)) {
            if (cin.eof()) {
                cout << "\nInput ended. Exiting calculator.\n";
                break;
            }

            cout << "Invalid input! Please enter a valid number.\n";
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            continue;
        }

        cout << "Enter second number: ";
        if (!(cin >> num2)) {
            if (cin.eof()) {
                cout << "\nInput ended. Exiting calculator.\n";
                break;
            }

            cout << "Invalid input! Please enter a valid number.\n";
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            continue;
        }

        switch (choice) {
            case 1:
                result = add(num1, num2);
                cout << "Result: " << result << '\n';
                break;

            case 2:
                result = subtract(num1, num2);
                cout << "Result: " << result << '\n';
                break;

            case 3:
                result = multiply(num1, num2);
                cout << "Result: " << result << '\n';
                break;

            case 4:
                if (num2 == 0) {
                    cout << "Error: Division by zero is not allowed.\n";
                } else {
                    result = divide(num1, num2);
                    cout << "Result: " << result << '\n';
                }
                break;
        }
    }

    return 0;
}


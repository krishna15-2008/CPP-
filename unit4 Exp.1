#include <iostream>
#include <cmath>
using namespace std;

// Function Overloading
class Calculator {
public:
    // Overloaded functions for addition
    int add(int a, int b) {
        return a + b;
    }
    
    double add(double a, double b) {
        return a + b;
    }
    
    int add(int a, int b, int c) {
        return a + b + c;
    }
    
    // Overloaded functions for subtraction
    int subtract(int a, int b) {
        return a - b;
    }
    
    double subtract(double a, double b) {
        return a - b;
    }
    
    // Overloaded functions for multiplication
    int multiply(int a, int b) {
        return a * b;
    }
    
    double multiply(double a, double b) {
        return a * b;
    }
    
    // Overloaded functions for division
    double divide(int a, int b) {
        if (b == 0) {
            cout << "Division by zero!" << endl;
            return 0;
        }
        return (double)a / b;
    }
    
    double divide(double a, double b) {
        if (b == 0) {
            cout << "Division by zero!" << endl;
            return 0;
        }
        return a / b;
    }
};

// Operator Overloading
class Distance {
private:
    int feet;
    int inches;

public:
    Distance() {
        feet = 0;
        inches = 0;
    }
    
    Distance(int f, int i) {
        feet = f;
        inches = i;
        normalize();
    }
    
    void normalize() {
        if (inches >= 12) {
            feet += inches / 12;
            inches = inches % 12;
        }
    }
    
    // Overloading + operator
    Distance operator+(const Distance &d) {
        Distance result;
        result.feet = feet + d.feet;
        result.inches = inches + d.inches;
        result.normalize();
        return result;
    }
    
    // Overloading - operator
    Distance operator-(const Distance &d) {
        Distance result;
        int totalInches1 = feet * 12 + inches;
        int totalInches2 = d.feet * 12 + d.inches;
        int diff = totalInches1 - totalInches2;
        if (diff < 0) {
            cout << "Negative distance!" << endl;
            return Distance(0, 0);
        }
        result.feet = diff / 12;
        result.inches = diff % 12;
        return result;
    }
    
    // Overloading ++ operator (prefix)
    Distance operator++() {
        inches++;
        normalize();
        return *this;
    }
    
    // Overloading == operator
    bool operator==(const Distance &d) {
        return (feet == d.feet && inches == d.inches);
    }
    
    void display() {
        cout << feet << " feet " << inches << " inches" << endl;
    }
};

int main() {
    cout << "===== Function Overloading - Calculator =====" << endl;
    Calculator calc;
    
    cout << "Add integers: " << calc.add(5, 3) << endl;
    cout << "Add doubles: " << calc.add(5.5, 3.2) << endl;
    cout << "Add three integers: " << calc.add(5, 3, 2) << endl;
    cout << "Subtract integers: " << calc.subtract(10, 4) << endl;
    cout << "Multiply doubles: " << calc.multiply(4.5, 2.0) << endl;
    cout << "Divide integers: " << calc.divide(10, 3) << endl;
    
    cout << "\n===== Operator Overloading - Distance =====" << endl;
    Distance d1(5, 8);
    Distance d2(3, 6);
    
    cout << "Distance 1: ";
    d1.display();
    cout << "Distance 2: ";
    d2.display();
    
    Distance d3 = d1 + d2;
    cout << "d1 + d2 = ";
    d3.display();
    
    Distance d4 = d1 - d2;
    cout << "d1 - d2 = ";
    d4.display();
    
    ++d1;
    cout << "After ++d1: ";
    d1.display();
    
    cout << "d1 == d2: " << (d1 == d2 ? "True" : "False") << endl;
    
    return 0;
}

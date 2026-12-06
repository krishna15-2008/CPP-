#include <iostream>
#include <string>
#include <cmath>
using namespace std;

// Base class
class Shape {
protected:
    string color;
    
public:
    Shape() {
        color = "Unknown";
    }
    
    Shape(string c) {
        color = c;
    }
    
    // Virtual functions for runtime polymorphism
    virtual void draw() {
        cout << "Drawing a generic shape..." << endl;
    }
    
    virtual float area() {
        return 0;
    }
    
    virtual float perimeter() {
        return 0;
    }
    
    // Function Overriding demonstration
    virtual void displayInfo() {
        cout << "Color: " << color << endl;
        cout << "Area: " << area() << endl;
        cout << "Perimeter: " << perimeter() << endl;
    }
    
    virtual ~Shape() {}
};

// Derived class - Circle
class Circle : public Shape {
private:
    float radius;
    
public:
    Circle() : Shape() {
        radius = 0;
    }
    
    Circle(string c, float r) : Shape(c) {
        radius = r;
    }
    
    // Override virtual functions
    void draw() override {
        cout << "Drawing a circle of radius " << radius << endl;
    }
    
    float area() override {
        return 3.14159 * radius * radius;
    }
    
    float perimeter() override {
        return 2 * 3.14159 * radius;
    }
    
    void displayInfo() override {
        cout << "--- Circle Details ---" << endl;
        Shape::displayInfo();
        cout << "Radius: " << radius << endl;
    }
};

// Derived class - Square
class Square : public Shape {
private:
    float side;
    
public:
    Square() : Shape() {
        side = 0;
    }
    
    Square(string c, float s) : Shape(c) {
        side = s;
    }
    
    void draw() override {
        cout << "Drawing a square of side " << side << endl;
    }
    
    float area() override {
        return side * side;
    }
    
    float perimeter() override {
        return 4 * side;
    }
    
    void displayInfo() override {
        cout << "--- Square Details ---" << endl;
        Shape::displayInfo();
        cout << "Side: " << side << endl;
    }
};

// Derived class - Triangle
class Triangle : public Shape {
private:
    float side1, side2, side3;
    
public:
    Triangle() : Shape() {
        side1 = side2 = side3 = 0;
    }
    
    Triangle(string c, float s1, float s2, float s3) : Shape(c) {
        side1 = s1;
        side2 = s2;
        side3 = s3;
    }
    
    void draw() override {
        cout << "Drawing a triangle with sides " << side1 << ", " << side2 << ", " << side3 << endl;
    }
    
    float area() override {
        float s = (side1 + side2 + side3) / 2;
        return sqrt(s * (s-side1) * (s-side2) * (s-side3));
    }
    
    float perimeter() override {
        return side1 + side2 + side3;
    }
    
    void displayInfo() override {
        cout << "--- Triangle Details ---" << endl;
        Shape::displayInfo();
        cout << "Sides: " << side1 << ", " << side2 << ", " << side3 << endl;
    }
};

// Function to demonstrate runtime polymorphism
void processShape(Shape *shape) {
    cout << "\nProcessing Shape:" << endl;
    shape->draw();
    shape->displayInfo();
}

int main() {
    cout << "===== Runtime Polymorphism =====" << endl;
    
    // Creating objects
    Circle circle("Red", 5);
    Square square("Blue", 4);
    Triangle triangle("Green", 3, 4, 5);
    
    // Base class pointers pointing to derived objects
    Shape *shape1 = &circle;
    Shape *shape2 = &square;
    Shape *shape3 = &triangle;
    
    cout << "Runtime polymorphism with base class pointers:" << endl;
    processShape(shape1);
    processShape(shape2);
    processShape(shape3);
    
    cout << "\n===== Array of Shapes (Polymorphic) =====" << endl;
    Shape *shapes[3];
    shapes[0] = new Circle("Yellow", 3);
    shapes[1] = new Square("Purple", 5);
    shapes[2] = new Triangle("Orange", 6, 8, 10);
    
    for (int i = 0; i < 3; i++) {
        shapes[i]->displayInfo();
        cout << endl;
        delete shapes[i];
    }
    
    return 0;
}

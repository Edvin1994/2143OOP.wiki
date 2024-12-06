 1. Abstract Base Class
An abstract class is a class that cannot be instantiated. It typically contains at least one pure virtual function.


#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() = 0;  // Pure virtual function
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

int main() {
    // Shape shape;  // Error: Cannot instantiate abstract class
    Circle circle;
    circle.draw();  // Output: Drawing Circle
    return 0;
}


2. Abstract Class
An abstract class may contain both pure virtual functions (abstract methods) and concrete functions.

cpp
Copy code
class AbstractClass {
public:
    virtual void show() = 0;  // Pure virtual function
    void display() { cout << "Displaying Abstract Class" << endl; }
};

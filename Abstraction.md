 3. Abstraction
Abstraction is the process of hiding the internal implementation details and showing only the essential features of an object.

cpp
Copy code
class Car {
public:
    void startEngine() { cout << "Engine started" << endl; }
    void stopEngine() { cout << "Engine stopped" << endl; }
};
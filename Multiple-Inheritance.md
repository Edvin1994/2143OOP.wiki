Multiple Inheritance
Multiple inheritance allows a class to inherit from more than one base class.


class Vehicle {
public:
    void start() { std::cout << "Vehicle started" << std::endl; }
};

class Car : public Vehicle {
public:
    void drive() { std::cout << "Car driving" << std::endl; }
};
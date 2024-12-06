Classes and Objects
A class is a blueprint for creating objects, and an object is an instance of a class.


class Car {
public:
    void drive() {
        std::cout << "Driving the car" << std::endl;
    }
};

int main() {
    Car myCar;  // object of class Car
    myCar.drive();
    return 0;
}
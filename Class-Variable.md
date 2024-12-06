Class Variable
A class variable is a static variable that is shared by all instances of a class.


class Car {
public:
    static int carCount; // Class variable
    Car() {
        carCount++;
    }
};

int Car::carCount = 0;  // Initialization of static variable
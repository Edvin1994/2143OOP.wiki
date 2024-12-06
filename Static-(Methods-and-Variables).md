Static (Methods and Variables)
A static method or variable belongs to the class rather than an instance of the class.


class Car {
public:
    static int count; // Static variable
    static void displayCount() { std::cout << "Car count: " << count << std::endl; }
};

int Car::count = 0; // Initialize static variable
Constructors and Destructors
A constructor is a special function that initializes objects. A destructor cleans up before the object is destroyed.


class Car {
public:
    Car() { std::cout << "Car created!" << std::endl; } // Constructor
    ~Car() { std::cout << "Car destroyed!" << std::endl; } // Destructor
};
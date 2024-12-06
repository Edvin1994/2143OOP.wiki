Deep Copy
A deep copy involves creating a new object and copying all of the data from the original object, including dynamically allocated memory.


class Car {
public:
    std::string *model;
    Car(const std::string &m) {
        model = new std::string(m);
    }
    Car(const Car &other) {
        model = new std::string(*other.model); // Deep copy
    }
};
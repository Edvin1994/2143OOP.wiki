Inheritance
Inheritance allows one class to inherit properties and methods from another.


class Animal {
public:
    void eat() { std::cout << "Eating" << std::endl; }
};

class Dog : public Animal {
public:
    void bark() { std::cout << "Barking" << std::endl; }
};
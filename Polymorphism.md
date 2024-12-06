Polymorphism
Polymorphism allows one interface to be used for a general class of actions. The specific action depends on the object.


class Animal {
public:
    virtual void sound() { std::cout << "Animal sound" << std::endl; }
};

class Dog : public Animal {
public:
    void sound() override { std::cout << "Woof" << std::endl; }
};
Composition
Composition is a design principle where one class contains objects of another class.


class Engine {
public:
    void start() { std::cout << "Engine starting" << std::endl; }
};

class Car {
private:
    Engine engine; // Composition
public:
    void start() { engine.start(); }
};
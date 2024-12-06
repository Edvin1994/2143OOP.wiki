Design Patterns (e.g., Singleton, Factory, Observer)
Design patterns are common solutions to recurring design problems.

Singleton ensures a class has only one instance and provides a global point of access.

class Singleton {
private:
    static Singleton* instance;
    Singleton() {}
public:
    static Singleton* getInstance() {
        if (!instance) {
            instance = new Singleton();
        }
        return instance;
    }
};
Singleton* Singleton::instance = nullptr;
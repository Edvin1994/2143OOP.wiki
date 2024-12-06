Encapsulation
Encapsulation is the bundling of data and methods that operate on the data, restricting access to some of the object's components.


class Car {
private:
    int speed;  // Encapsulated data
public:
    void setSpeed(int s) { speed = s; }
    int getSpeed() { return speed; }
};
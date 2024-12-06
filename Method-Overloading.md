Method Overloading
Method overloading is defining multiple methods with the same name but different parameters.


class Math {
public:
    int add(int a, int b) {
        return a + b;
    }
    double add(double a, double b) {
        return a + b;
    }
};
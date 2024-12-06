Friends
A friend function or class can access private and protected members of another class.


class Box {
private:
    int width;
public:
    Box() : width(10) {}
    friend void printWidth(Box b);  // Friend function declaration
};

void printWidth(Box b) {
    std::cout << "Width: " << b.width << std::endl;  // Can access private member
}
Access Modifiers (Public, Private, Protected)
Access modifiers control the visibility and accessibility of class members.

Public: Accessible from anywhere.
Private: Accessible only within the class.
Protected: Accessible within the class and derived classes.
cpp
Copy code
class MyClass {
public:
    int publicVar;  // Can be accessed anywhere
private:
    int privateVar; // Can only be accessed within the class
protected:
    int protectedVar; // Can be accessed within the class and derived classes
};
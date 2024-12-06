Operator Overloading
Operator overloading allows defining custom behavior for operators.


class Complex {
public:
    int real, imag;
    Complex operator + (const Complex& c) {
        Complex temp;
        temp.real = real + c.real;
        temp.imag = imag + c.imag;
        return temp;
    }
};
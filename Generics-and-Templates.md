Generics and Templates
Templates allow writing generic code that works with any data type.


template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    std::cout << add(3, 4) << std::endl;  // Works with integers
    std::cout << add(3.5, 4.5) << std::endl;  // Works with floats
    return 0;
}
Exception Handling
Exception handling involves using try, catch, and throw to manage errors or exceptional conditions.


try {
    int x = 0;
    if (x == 0) throw std::runtime_error("Cannot divide by zero");
}
catch (const std::exception &e) {
    std::cout << "Error: " << e.what() << std::endl;
}
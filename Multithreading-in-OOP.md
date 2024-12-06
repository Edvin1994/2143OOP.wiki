Multithreading in OOP
Multithreading allows multiple threads of execution in a program.


#include <thread>
#include <iostream>

void printMessage() {
    std::cout << "Hello from thread!" << std::endl;
}

int main() {
    std::thread t(printMessage);  // Create a thread
    t.join();  // Wait for the thread to finish
    return 0;
}
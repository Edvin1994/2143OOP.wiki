Memory Management (Garbage Collection, Pointers)
Memory management refers to the process of dynamically allocating and deallocating memory.


int* ptr = new int(10);  // Dynamically allocated memory
std::cout << *ptr << std::endl;
delete ptr;  // Free the memory
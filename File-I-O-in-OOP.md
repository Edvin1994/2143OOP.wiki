File I/O in OOP
File input/output (I/O) refers to reading from and writing to files.


#include <fstream>
#include <iostream>

int main() {
    std::ofstream outFile("example.txt");
    outFile << "Hello, World!" << std::endl;
    outFile.close();

    std::ifstream inFile("example.txt");
    std::string content;
    std::getline(inFile, content);
    std::cout << content << std::endl;
    inFile.close();
    return 0;
}
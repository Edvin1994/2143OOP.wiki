Collections and Iterators
Collections refer to data structures (like arrays, vectors, etc.), and iterators are used to traverse through collections.

#include <vector>
#include <iostream>
using namespace std;

int main() {
    vector<int> nums = {1, 2, 3, 4};
    for (auto it = nums.begin(); it != nums.end(); ++it) {
        cout << *it << " ";
    }
    return 0;
}
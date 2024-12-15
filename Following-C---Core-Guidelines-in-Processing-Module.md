1. `biquadratic.cpp`

Some of the C++ core guidelines that are followed in `biquadratic.cpp` are :

* The use of `std::vector` instead of raw pointers helps. [Resource.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii)
* All member variables (a0, a1, a2, b1, b2) are initialized in the constructor to prevent undefined behavior. [Philosophy.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#p2-write-in-iso-standard-c)
* The functions like filter, setSamplingRate, and setBandWidth are clearly defined. [Function.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-package)

Clang-Tidy Test - 

![Screenshot from 2024-12-15 22-01-01](https://github.com/user-attachments/assets/02471b9e-0917-49a0-ac92-6dfd7d458913)

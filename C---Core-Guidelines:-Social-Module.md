1. `robotInterface.cpp`

- Pass Strings by Reference to Avoid Unnecessary Copies [Function.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f16-for-in-parameters-pass-cheaply-copied-types-by-value-and-others-by-reference-to-const)

Clang-Tidy (Before & After):

![image](https://github.com/user-attachments/assets/c027ab8b-cb49-4bb9-bbda-0579b0fe3ccf)

 
`robotInterface.h`

Some changes to above .h files to match the function declaration in .cpp files. 

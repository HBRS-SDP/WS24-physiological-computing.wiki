Run the following command to test any of your .cpp file:

- `sudo apt install clang-tidy`

- `clang-tidy src/Processing/biquadratic.cpp -checks='cppcoreguidelines-*' -- -std=c++17 -I/home/prachisheth/WS24-physiological-computing/HriPhysioLib/include`

change the path as necessary
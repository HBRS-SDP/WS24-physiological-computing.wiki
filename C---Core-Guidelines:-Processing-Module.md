1. `biquadratic.cpp`

Some of the C++ core guidelines that are followed in `biquadratic.cpp` are :

* The use of `std::vector` instead of raw pointers helps. [Resource.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii)
* All member variables (a0, a1, a2, b1, b2) are initialized in the constructor to prevent undefined behavior. [Philosophy.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#p2-write-in-iso-standard-c)
* The functions like filter, setSamplingRate, and setBandWidth are clearly defined. [Function.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-package)

Clang-Tidy Test - 

![Screenshot from 2024-12-15 22-01-01](https://github.com/user-attachments/assets/02471b9e-0917-49a0-ac92-6dfd7d458913)

2. `butterworthBandNoch.cpp`

C++ core guidelines that are followed in `butterworthBandNoch.cpp` are :

* `hriPhysio::Processing::pi` should ideally be declared as `constexpr` so you can’t change the value by mistake. [Expressions and statements.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es25-declare-an-object-const-or-constexpr-unless-you-want-to-modify-its-value-later-on)
* Avoid “magic constants”; use symbolic constants [Expressions and statements.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants)
Clang-Tidy Test(Before) - 

![Screenshot from 2025-01-16 14-22-16](https://github.com/user-attachments/assets/4e79f448-3eb4-4258-8e16-7183e011b58f)


Clang-Tidy Test(After) -
 
![Screenshot from 2025-01-16 14-21-10](https://github.com/user-attachments/assets/edd0de9e-288c-4d87-b5aa-673ae704e7cb)

3. `butterworthBandPass.cpp`

* Avoid “magic constants”; use symbolic constants [Expressions and statements.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants)

Clang-Tidy Test -

![Screenshot from 2025-02-26 12-20-21](https://github.com/user-attachments/assets/0433f3f9-6501-40a0-a145-7216e6911e85)

4. `butterworthHighPass.cpp`

* Avoid “magic constants”; use symbolic constants [Expressions and statements.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants)

* All variables are initialized to prevent undefined behavior. [Philosophy.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#p2-write-in-iso-standard-c)

Clang-Tidy Test -

![Screenshot from 2025-02-26 12-48-29](https://github.com/user-attachments/assets/27e3af1d-6f07-4a13-b88d-f66b7793edaa)

5. `butterworthLowPass.cpp`

- Same changes as the `butterworthHighPass.cpp` file.

6. `hilbertTransform.cpp`

- Avoid “magic constants”; use symbolic constants [Expressions and statements.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants)
- Avoid Complicated Values [Expressions and statements.40](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es40-avoid-complicated-expressions)
- Prefer `std::vector` to array [Interfaces.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i1-make-interfaces-explicit)

Clang-Tidy Test (Before):
![Screenshot from 2025-02-28 12-09-23](https://github.com/user-attachments/assets/bf75cc5a-1923-4774-b9be-4664a83c2ce1)
Clang-Tidy Test (After):

![Screenshot from 2025-02-28 12-30-45](https://github.com/user-attachments/assets/aea429d1-6947-4a0a-993a-9ab4e8e47c76)

7. `spectrogram.cpp`

- Avoid “magic constants”; use symbolic constants [Expressions and statements.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants)
- Uninitialized Member Variable [Expressions and statements.20](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es20-always-initialize-an-object)
- Eliminate Unnecessary `return` Statement [Function.46](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f46-int-is-the-return-type-for-main)

Clang-Tidy Test (Before):
![Screenshot from 2025-02-28 13-03-36](https://github.com/user-attachments/assets/6f073f74-761c-4719-ab96-434b734fc464)


Clang-Tidy Test (After):
![Screenshot from 2025-02-28 13-03-53](https://github.com/user-attachments/assets/ac4729ff-21f3-4d86-b273-e0c37749fc6f)


- `hilbertTransform.h`, `spectrogram.h`.

Some changes to above .h files to match the function declaration in .cpp files. 
1. ## streamerFactory.cpp

- Before Clang-tidy test
![image](https://github.com/user-attachments/assets/254b40a6-caa2-4498-b714-d1e1df2064f6)

- Guidelines followed:
  - I: Interfaces:
    - [I.11](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i11-never-transfer-ownership-by-a-raw-pointer-t-or-reference-t): Never transfer ownership by a raw pointer (T*) or reference (T&). <br> The warning occurs because `new` dynamically allocates memory, but the function returns a raw pointer instead of using a smart pointer. This can lead to memory leaks if the caller does not properly delete the returned object. Hence the ideal solution is to use `std::unique_ptr`. It ensures that the dynamically allocated object is deleted when it goes out of scope and enforces single ownership. However in our case we cannot use `std::unique_ptr` since the ownership will return to different address depending on whether ROS os LSL is used. Hence we have used `make_unique<>().release()` to Return a Raw Pointer because we have to keep the raw pointer and still release the ownership from std::unique_ptr 

- After Clang-tidy test:
![image](https://github.com/user-attachments/assets/3b0223fe-2bf4-4731-bbfe-e74bc523caa1)

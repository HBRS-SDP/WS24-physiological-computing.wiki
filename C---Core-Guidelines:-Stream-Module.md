1. ## csvStreamer.cpp

- Before Clang-tidy test: 
![before - csvStreamer](https://github.com/user-attachments/assets/d46b7a5c-a525-4f19-8fa8-d8d491485701)

- Guidelines followed:
  - ES: Expressions and statements
    - [ES.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants): Avoid “magic constants”; use symbolic constants

- After Clang-tidy test:
![after - csvStreamer](https://github.com/user-attachments/assets/9417aed5-edc5-4002-b0ab-c0edd7ca74f9)

### csvStreamer.h 

- Before CLang-tidy test:
![image](https://github.com/user-attachments/assets/30edc591-2a25-4a69-ab44-4a28ebde3d3f)

- Guidelines followed:
  - C: Classes and class hierarchies
    - [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c21-if-you-define-or-delete-any-copy-move-or-destructor-function-define-or-delete-them-all): If you define or =delete any copy, move, or destructor function, define or =delete them all. Add default implementations for special member functions to follow the Rule of Five.
    - [C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c35-a-base-class-destructor-should-be-either-public-and-virtual-or-protected-and-non-virtual): A base class destructor should be either public and virtual, or protected and non-virtual. Since CsvStreamer is derived from StreamerInterface, it should have a virtual destructor to ensure proper cleanup of derived class objects when deleted via a base class pointer.

- After Clang-tidy test:
![image](https://github.com/user-attachments/assets/fdde59d2-3c7d-4346-934d-ed84d6420026)


2. ## lslStreamer.cpp

- Before Clang-tidy test:
![before - lslStreamer](https://github.com/user-attachments/assets/246f61a0-a000-4d9c-b2d6-fd93ac9535c3)

- Guidelines followed:
  - ES: Expressions and statements
    - [ES.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es20-always-initialize-an-object): Always initialize an object. Variable 'cf_type' is not initialized
    - [ES.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants): Avoid “magic constants”; use symbolic constants 
    - [ES.46](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es46-avoid-lossy-narrowing-truncating-arithmetic-conversions): Avoid lossy (narrowing, truncating) arithmetic conversions. Implicit conversions should be made using the variables `num_channels, sampling_rate and frame_length`.
 
  - I: Interfaces
    - [I.11](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i11-never-transfer-ownership-by-a-raw-pointer-t-or-reference-t): Never transfer ownership by a raw pointer (T*) or reference (T&)

- After Clang-tidy test:
![after - lslStreamer](https://github.com/user-attachments/assets/8a48f17d-89a9-41f9-a9e0-48abf38c3e29)

### lslStreamer.h
- Before Clang-tidy test:
![image](https://github.com/user-attachments/assets/97122f36-e053-4786-b852-5a63ca05bce7)

- Guidelines followed:
  - C: Classes and class hierarchies
    - [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c21-if-you-define-or-delete-any-copy-move-or-destructor-function-define-or-delete-them-all): If you define or =delete any copy, move, or destructor function, define or =delete them all. Add default implementations for special member functions to follow the Rule of Five.
    - [C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c35-a-base-class-destructor-should-be-either-public-and-virtual-or-protected-and-non-virtual): A base class destructor should be either public and virtual, or protected and non-virtual. Since CsvStreamer is derived from StreamerInterface, it should have a virtual destructor to ensure proper cleanup of derived class objects when deleted via a base class pointer.

- After Clang-tidy test:
![image](https://github.com/user-attachments/assets/3c1fd7d5-17f9-426f-927f-1f735020e3d2)


3. ## rosStreamer.cpp

- Before Clang-tidy test:
![before - rosStreamer](https://github.com/user-attachments/assets/fb07ce40-b409-46b8-8450-87c66b02e9f1)

- Guidelines followed:
  - Pro safety: Type-safety profile
    - [Type.6](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Pro-type-memberinit): Always initialize a data member: [always initialize](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Res-always), possibly using [default constructors](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-default0) or [default member initializers](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-in-class-initializer). Clang-Tidy is complaining because sub and pub are uninitialized. The fix is explicit member initialization.
  - ES: Expressions and statements
    - [ES.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants): Avoid “magic constants”; use symbolic constants. There was a magic number 1000 in pub_buffer, replaced that with a variable.
  - A Missing ROS header file error persists even though the header file exists and is in the correct directory. This error is related to the fact that the library cannot communicate properly with the ROS libraries in the local machine. The error can also be caused by the library requiring an ROS1 interface rather than ROS2.  

- After Clang-tidy test:
![after - rosStreamer](https://github.com/user-attachments/assets/f0504aba-b132-421c-a9ba-368440e53d1c)

4. ## streamerInterface.cpp

- Before Clang-tidy test:
![image](https://github.com/user-attachments/assets/1a2fd9cd-15c7-48e6-bd5e-24a805905df0)

- Guidelines followed:
  - Pro safety: Type-safety profile
    - [Type.6](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Pro-type-memberinit): Always initialize a data member: [always initialize](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Res-always), possibly using [default constructors](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-default0) or [default member initializers](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-in-class-initializer). Clang-Tidy is complaining because sampling_rate and var, are uninitialized. The fix is explicit member initialization.

- After Clang-tidy test:
![image](https://github.com/user-attachments/assets/c1707550-1428-40b6-a30d-dd3006ec1ad6)

### streamerInterface.h

- Before Clang-tidy test:
![image](https://github.com/user-attachments/assets/173c49c6-01b7-4b7c-a80d-c3b6bca0b5fb)

- Guidelines followed:
  - C: Classes and class hierarchies
    - [C.21](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c21-if-you-define-or-delete-any-copy-move-or-destructor-function-define-or-delete-them-all): If you define or =delete any copy, move, or destructor function, define or =delete them all. Add default implementations for special member functions to follow the Rule of Five.
    - [C.35](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c35-a-base-class-destructor-should-be-either-public-and-virtual-or-protected-and-non-virtual): A base class destructor should be either public and virtual, or protected and non-virtual. Since CsvStreamer is derived from StreamerInterface, it should have a virtual destructor to ensure proper cleanup of derived class objects when deleted via a base class pointer.

5. ## yarpStreamer.cpp

- Before Clang-tidy test:
![image](https://github.com/user-attachments/assets/37cc8b45-2423-44c0-9e21-d5aad3f6f872)

- Guidelines followed:
  - Pro safety: Type-safety profile
    - [Type.6](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Pro-type-memberinit): Always initialize a data member: [always initialize](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Res-always), possibly using [default constructors](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-default0) or [default member initializers](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-in-class-initializer). Clang-Tidy is complaining because temp is uninitialized. The fix is explicit member initialization.

- After Clang-tidy test:
![image](https://github.com/user-attachments/assets/5c9c1448-c8c0-4923-9794-c39fcffde57b)


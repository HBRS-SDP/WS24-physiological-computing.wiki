1. ### csvStreamer.cpp

- Before Clang-tidy test: 
![before - csvStreamer](https://github.com/user-attachments/assets/d46b7a5c-a525-4f19-8fa8-d8d491485701)

- Guidelines followed:
  - ES: Expressions and statements
    - [ES.45](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es45-avoid-magic-constants-use-symbolic-constants): Avoid “magic constants”; use symbolic constants

- After Clang-tidy test:
![after - csvStreamer](https://github.com/user-attachments/assets/9417aed5-edc5-4002-b0ab-c0edd7ca74f9)

2. ### lslStreamer.cpp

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



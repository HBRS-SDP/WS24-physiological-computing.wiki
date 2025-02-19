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
    - [ES.46](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es46-avoid-lossy-narrowing-truncating-arithmetic-conversions): Avoid lossy (narrowing, truncating) arithmetic conversions. Implicit conversions should be made using the variables `num_channels, sampling_rate and frame_length`. 



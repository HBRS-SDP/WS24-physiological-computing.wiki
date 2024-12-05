# Here we plan to write the errors that we solved in the library

- The `#include<>` was pointing towards the absolute path in most of the header and cpp files. We changed it to `#include""` so that the relative path holds. Additionally the relative path was pointing towards the wrong directory. <br>
[CPP Core guidelines- SF.11, SF.12, SF.13](https://github.com/isocpp/CppCoreGuidelines/blob/8557755adb84a72d88a0078d7ebe349bc8e93145/CppCoreGuidelines.md#sf11-header-files-should-be-self-contained)
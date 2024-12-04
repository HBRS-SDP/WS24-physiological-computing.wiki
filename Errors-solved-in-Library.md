# Here we plan to write the errors that we solved in the library

- The `#include<>` was pointing towards the absolute path in most of the header and cpp files. We changed it to `#include""` so that the relative path holds. Additionally the relative path was pointing that the wrong directory.
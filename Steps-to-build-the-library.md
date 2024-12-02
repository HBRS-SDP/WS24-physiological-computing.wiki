# Steps to build the library

- Start by cloning the repository in you local workspace. Make sure to clone the branch "ayush-branch" for now.
- The git submodule links have been updated to point at the right location. 
- Run the following set of commands 
    - `git submodule init`
    - `git submodule update`
    - `mkdir build && cd build` (`rm -rf build` if an old build folder already exists)
    - `cmake ..`
    - `sudo cmake --build . --config Release --target install`

- However doing only this will give an error. Make sure to first also clone and build the [Lab Streaming Layer](https://github.com/sccn/labstreaminglayer?tab=readme-ov-file) in your local workspace before building this repository.
- This has to be done because the LSL will install its dependencies in your /usr/local/lib folder which will be required by the HRIphysioLib repository to build successfully. 
- You can follow [this](https://github.com/sccn/labstreaminglayer/wiki/INSTALL#regarding-the-install-target) set of instructions to install the LSL repository in your local workspace.
- Make sure to update the submodules before building LSL.
- I have attached a screenshot of the successful build.
![Successbuild](https://github.com/user-attachments/assets/ef8cddca-5c33-4a10-9d19-39d25ac8b48d)

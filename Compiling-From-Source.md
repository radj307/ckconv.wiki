# Compiling From Source
Compiling from source is easy, and has been tested on Windows 10 x64 & Debian 11 x64.  

_Note: This project requires a compiler that is compatible with C++20 features like concepts._

## Dependencies
- [CMake](https://cmake.org/download/) _v3.20 or later_
- A compiler compatible with C++20.
- [307lib](https://github.com/radj307/307lib) _(This is included as a submodule and __does not__ require you to download it separately)_

## Process
1. Open a terminal in a location of your choice, then clone the repository:  
`git clone https://github.com/radj307/Gamebryo-Engine-Unit-Converter`
2. Initialize & update submodules to retrieve the dependencies  
`git submodule init && git submodule update --recursive`
3. Build using your preferred method.  
  See [here](https://cmake.org/cmake/help/v3.22/manual/cmake.1.html) for CMake CLI documentation.  
  See [here](https://cmake.org/cmake/help/v3.22/manual/cmake-gui.1.html) for CMake-GUI documentation.  

## Contributing
Contributions are always welcome, if you want to add a new feature or fix a bug feel free to open a pull request!  
_A Note on Bugfix PRs: Please open an [issue](https://github.com/radj307/Gamebryo-Engine-Unit-Converter/issues) on this repository before (or immediately after) submitting a PR so I can keep track of what the PR is fixing._
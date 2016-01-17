##1. Download and Install CMake
Download CMake from [here](https://cmake.org/download/).
Then install it.

##2. Build the project with CMake
### In Windows
```shell
cd 'Your project path'
mkdir build
cd build
cmake -G 'NMake Makefiles' -D CMAKE_BUILD_TYPE=Release ..
nmake
```
### In Linux
```shell
cd 'Your project path'
mkdir build
cd build
cmake -G 'Unix Makefiles' -D CMAKE_BUILD_TYPE=Release ..
make
```
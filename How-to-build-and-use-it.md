# How to build it?

## 1. Download and install CMake
Download CMake from [here](https://cmake.org/download/).
Then install it.

## 2. Build the project with CMake
### In Windows
Use nmake(you need load the compile environment by running the "vcvarsall.bat"):
```shell
cd "Your project path"
mkdir build
cd build
cmake -G "NMake Makefiles" -D CMAKE_BUILD_TYPE=Release ..
nmake
```

Use visual studio(e.g. visual studio 14 2015,you need install it first):
```shell
cd "Your project path"
mkdir build
cd build
cmake -G "Visual Studio 14 2015" -D CMAKE_BUILD_TYPE=Release ..
```
Then run the NarcissisticNumber.sln.

### In Linux
```shell
cd "Your project path"
mkdir build
cd build
cmake -G "Unix Makefiles" -D CMAKE_BUILD_TYPE=Release ..
make
```

# How to use it?
The Normal Mode:
```NarNum n <base>```

The Test Mode(Using for CTest):
```NarNum t <base>```
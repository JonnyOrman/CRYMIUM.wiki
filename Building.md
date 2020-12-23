## Requirements

Make sure you have the following installed:
- Git
- CMake
- Visual Studio
- CryEngine 5.6

## Build Steps

- Clone the repository.
- Open a command prompt in the cloned repository directory and create a new directory called "build" by running the following:
```
mkdir build
```
- Change to the new `build` directory:
```
cd build
```
- Use CMake to build the CRYMIUM code and produce a Visual Studio solution:
```
cmake -G "Visual Studio 16" -A x64 ../code
```
- Open `build/CRYMIUM.sln` in Visual Studio.
- With the solution open in Visual Studio, select `Build > Build Solution`.
# PROJECT DIARY

A small overview of how my project progresses during the internship.  
Will be fun to see the development stages throughout my own process.

## Week 1

Full of excitement and ready for work.
Started reading about certain tools that might be needed for running an application on a Raspberry Pi 5 and accessing it remotely.

### Tags:
- GDB Server
- SSH (Accessing and copying files via SSH)
- Cross compilation for target environment
- SDL2 (C Graphical Library)
- UFW
 
## Week 2 

When a simple hello world program was successfully compiled on my desktop and run on the Pi 5, complexity begins.  
Introduced to SDL2 and creating a running window that will later include graphics and maybe some simple API.  
Alot of "problems" occured when a library has to be compiled and statically linked to the binary that is supposed to be run on the Pi.  
Encountering copies of systems to target them while compiling.

### Tags:
- Setup REPO on personal GitHub
- CMake / Makefiles
- Linking/compiling libraries
- System copies of file systems on different architecturesw with rsynzc
- Restrucutre the build for x86 
- Have to include building in sysroot for ARM

## Week 3

Start the week with some refreshments of the basics in C++ and later carry on with the cross compilation for Raspberry Pi 5.  
A succesful compilation for both aarch64 and x86. Realizing that the SDL2 library provides another library for PNG hadnling requires another library.
After two days of VAB ready to tackle SDL2_image lib for posting a PNG/JPEG in the window.

### Tags:
- Cross compilation
- CMake
- learn.cpp
- ARM64
- SDL2_image lib
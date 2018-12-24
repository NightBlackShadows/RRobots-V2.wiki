# Windows
Begin with downloading Visual studio community edition and installing it.

Download SDL2, SDL2_image, SDL2_mixer, SDL2_net and SDL2_ttf and extract them to C:/lib/

The versions used in the project are:

* [SDL2-2.0.8](https://www.libsdl.org/release/SDL2-2.0.8.zip)
* [SDL2_ttf-2.0.14](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.14-win32-x86.zip)
* [SDL2_image-2.0.3](https://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.3-win32-x86.zip)
* [SDL2_mixer-2.0.2](https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.2-win32-x86.zip)
* [SDL2_net-2.0.1](https://www.libsdl.org/projects/SDL_net/release/SDL2_net-2.0.1-win32-x86.zip)

Open the RRobotsV2.sln file in visual studio and compile. Make it is compiling as a x86 program and not a x64! The game should now be in debug or release depending on what you compiled it as. Copy the .dll files from all the SDL2 directory's in to the debug/release folder and copy the Board, fonts and resources folder in the folder as well.

# Linux
Download the git and in terminal

Prequisits:
* SDL2
* SDL2_image
* SDL2_mixer
* SDL2_net
* SDL2_ttf
* Cmake
* gcc/g++

`cmake CMakeLists.txt`

`make`

Then run it with:

`./RRobots`
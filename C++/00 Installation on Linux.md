Update u r Arch first
```
sudo pacman -Syu
```
install base-devel
```
sudo pacman -S base-devel
```
Optionally, install `base-devel` if it’s not already present. This meta-package includes essential tools like `make`, `gcc`, `binutils`, and more.

Install GCC
```
sudo pacman -S gcc
```

```
gcc --version
```

 Install Clang (LLVM Compiler)
```
sudo pacman -S clang
```

Make is a classic tool for managing compilation via Makefiles.
```
sudo pacman -S make
```

CMake is a modern cross-platform build system used in many C/C++ projects.
```
sudo pacman -S cmake
```

using "Zed"

```
zeditor
```

run a file with this code 
```C++
g++ -std=c++17 -Wall -o main main.cpp
./main
```

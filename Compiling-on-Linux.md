# Compiling on Linux

***

## Requirements
- **GCC/G++ version 6 or higher**
- **CMake version 3.5 or higher**
- **SSL & cURL to pull required libraries**

## Required libraries 
- **libssl**
- **libcurl**
- **libcrypto**
- **libpthread**

***

### Ubuntu 17.04
- **Install CMake** `sudo apt install cmake`
- **Install g++** `sudo apt install g++`
- **Install SSL development library** `sudo apt install libssl-dev`
- **Install cURL development library** `sudo apt install libcurl4-openssl-dev`
- `cd` **into the root directory of the project**
- **Run** `cmake .`
- **Run** `make`

***

### Ubuntu 16.04
- **Add toolchain test builds repository/ppa** `sudo add-apt-repository ppa:ubuntu-toolchain-r/test`
- **Run** `sudo apt update`
- **Install CMake** `sudo apt install cmake`
- **Install SSL development library** `sudo apt install libssl-dev`
- **Install cURL development library** `sudo apt install libcurl4-openssl-dev`
- **Install g++ 6** `sudo apt install g++-6`
- **Change link from g++ version 5 to version 6** `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-6`
- **Check g++ version** `g++ --version` **it should be 6 or higher if it's not run** `sudo update-alternatives --config gcc`
- `cd` **into the root directory of the project**
- **Run** `cmake .`
- **Run** `make`

***

### Arch Linux based distributions
- **Install CMake (if not installed already)** `sudo pacman -S cmake`
- **Install SSL (if not installed already)** `sudo pacman -S openssl`
- **Install cURL (if not installed already)** `sudo pacman -S curl`
- **Install GCC (if not installed already)** `sudo pacman -S gcc`
- `cd` **into the root directory of the project**
- **Run** `cmake .`
- **Run** `make`

## Open a new issue if you have any problems or question
Building Ludo from source is for developers and contributors.

## Linux

 - `sudo apt install git go libopenal-dev xorg-dev`
 - `git clone --recursive https://github.com/libretro/ludo.git`
 - `go build`
 - `./ludo`

## Windows

 - Setup [Git Bash](https://gitforwindows.org/)
 - Setup [Go](https://golang.org/dl/)
 - Setup [MinGW-w64](https://sourceforge.net/projects/mingw-w64/) and add it to your PATH
 - Download http://static.kivutar.me/openal-soft-1.19.0-bin.zip and extract it for example in C:
 - `export CGO_CFLAGS="-I/c/openal-soft-1.19.0-bin/include/"`
 - `export CGO_LDFLAGS="-L/c/openal-soft-1.19.0-bin/build/Release/"`
 - `git clone --recursive https://github.com/libretro/ludo.git`
 - `go build`
 - `./ludo`

## Mac OS X

 - Setup XCode
 - Setup [Homebrew](https://brew.sh/)
 - `brew install go openal-soft`
 - `git clone --recursive https://github.com/libretro/ludo.git`
 - `go build`
 - `./ludo`
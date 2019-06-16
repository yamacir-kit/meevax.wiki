<h1 align="center">
  Meevax Lisp System 0
</h1>

<h3 align="center">
  The Meta Expression EVAluator and eXtensions.
</h3>

<div align="center">
  <a href="https://travis-ci.org/yamacir-kit/meevax">
    <img src="https://travis-ci.org/yamacir-kit/meevax.svg?branch=master" alt="Build Status"/>
  </a>
</div>

## Contents

- [Introduction](#Introduction)
- [Installation](#Installation)

## Introduction

Meevax Lisp is a lisp-1 programming language written in C++17.
This language aiming highly ABI level compatibility for modern C++ program.

<!-- Philip Greenspun said "Any sufficiently complicated C or FORTRAN program contains an ad hoc informally-specified bug-ridden slow implementation of half of Common Lisp" in "Tenth Rule of Programming". -->

Meevax gives
- NOT "ad-hoc informally-specified",
- NOT "bug-ridden",
- ~~NOT "slow"~~

implementation of FULL of Scheme (sorry, meevax is not Common Lisp)
to C++.

### Characteristic Features

- C++ RTTI based dynamic typing
- C++ standard smart pointer based **reference counting GC**
- Simple SECD machine based execution

## Usage

| Option | Example&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Effects |
|:-:|:--|:--|
| None | `$ meevax` | Start interactive mode with the standard library already imported. |
| None | `$ meevax < example.scm` | Execute the code in the file as if manually input in interactive mode, and then exit the program in the same way as if you input EOF. |

## Installation

Installation has been tested on Ubuntu 16.04 only.

### Dependency

- **C++17**
- **Boost C++ Libraries 1.58.0** (Ubuntu 16.04 default) or later
- **CMake 3.5.1** (Ubuntu 16.04 default) or later

### Ubuntu (16.04 or later)

``` bash
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install g++-7 libboost-all-dev
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 90 # might be harmful for your environment

git clone -b master http://github.com/yamacir-kit/meevax.git
mkdir -p meevax/build
cd meevax/build
cmake ..
make
```

## References

- TinyScheme ([http://tinyscheme.sourceforge.net/](http://tinyscheme.sourceforge.net/))
- SECDR-Scheme ([http://www.maroon.dti.ne.jp/nagar17/mulasame/](http://www.maroon.dti.ne.jp/nagar17/mulasame/))
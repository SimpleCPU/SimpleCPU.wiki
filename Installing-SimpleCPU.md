## Linux

SimpleCPU makes use of the following languages:
* Verilog
* SystemVerilog
* C
* Perl

The entire CPU hardware design is written using Verilog HDL. To compile and simulate the HDL code the following freely available simulator could be downloaded. 
Download the free Altera modelsim version (for linux) from their webiste:

https://www.altera.com/downloads/software/modelsim-starter/121.html

(Note: You need to be enrolled in a university to download this edition)

You can also download a reduced version of modelsim:
```
wget https://github.com/SimpleCPU/SimpleCPU/releases/download/v0.0.1/modelsim_reduced.tgz
```
Untar the tarball and set the path in the env variable:
```sh
tar -xvf modelsim_reduced.tgz
export PATH=$PATH:<Complete path to modelsim>/modelsim_reduced/linux
```

Note: The free version of modelsim supports 32-bit only. To install the dependent 32-bit libraries on a 64-bit linux machine:
```sh
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install libc6-dev-i386
sudo apt-get install gcc-multilib g++-multilib \
lib32z1 lib32stdc++6 lib32gcc1 \
expat:i386 fontconfig:i386 libfreetype6:i386 libexpat1:i386 libc6:i386 libgtk-3-0:i386 \
libcanberra0:i386 libpng12-0:i386 libice6:i386 libsm6:i386 libncurses5:i386 zlib1g:i386 \
libx11-6:i386 libxau6:i386 libxdmcp6:i386 libxext6:i386 libxft2:i386 libxrender1:i386 \
libxt6:i386 libxtst6:i386
```

Get the latest perl module:
```sh
sudo apt-get install perl
``` 
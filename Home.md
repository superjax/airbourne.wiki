# Using the STLink-V2 Debugger with QtCreator

first, make sure you are in the `dailout` group

`sudo adduser <user_name> dialout`

restart the computer


## Install the latest QtCreator

From my experience, the only way to get QtCreator to function is to download the latest edition of Qt, which comes bundled with QtCreator.

Go to [Qt Download](https://www.qt.io/download-open-source/) and click "Download Now"

then, 

``` bash
cd ~/Downloads
sudo chmod +x qt-unified-linux-x64-2.0.4-online.run  (or whatever the file name is)\
sudo ./qt-unified-linux-x64-2.0.4-online.run
```

you can skip the login, just make sure that QtCreator gets installed

## Install openocd

Open OCD (On-Chip-Debugger) is the software that will control the debugger.  We are going to install the version that is configured to work as a plugin for the eclipse IDE.  To get this version, go to the **[releases](https://github.com/gnuarmeclipse/openocd/releases)** page of the OpenOCD github page and download the latest `.tgz` file


```bash
cd ~/Downloads
tar -xvf gnuarmeclipse-openocd-debian32-0.10.0-201610281609-dev.tgz (or whatever)
sudo mv openocd /opt/.
```

Then, for convenience, I normally create a script to run openocd for me.  Here is my `start_openocd_f1` script


``` bash
#!/bin/bash
```

## Install ARM compiler

The ARM compiler will take your C and C++ code and turn it into ARM ELF files that can be loaded to the microprocessor.

The easiest place to get these is from [launchpad](https://launchpad.net/gcc-arm-embedded/+download).  Download the latest `.tar.bz2` file for Linux.

``` bash
cd ~/Downloads
tar -xvf gcc-arm-none-eabi-5_4-2016q3-20160926-linux.tar.bz2 
sudo mv gcc-arm-none-eabi-5_4-2016q3 /opt/.
```

Then install 32-bit python bindings (QtCreator needs this to run GDB)

``` bash
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libpython2.7:i386
```

## Configure QtCreator for ARM Development

Open up the new QtCreator you just installed (make sure it's the new one, and not the version you get from `apt-get`)

Let's first turn on the "Bare Metal Plugin"

Help -> About Plugins -> Enable "Bare Metal"

Restart QtCreator

Now, we're going to configure a new "Kit" for ARM development (this allows you to quickly switch back and forth between ARM and normal development)

First, tell QtCreator where to find the compiler

Tools -> Options -> Build & Run -> Compilers -> Add -> GCC -> C++.  Name the new compiler "GCC ARM" (or something) and point the compiler path to where you just installed your fresh GCC.
`/opt/gcc-arm-none-eabi-5_4-2016q3/bin/arm-none-eabi-g++`

Do the same for GCC (if you are going to be doing any C-only code)

Tools -> Options -> Build & Run -> Compilers -> Add -> GCC -> C.
`/opt/gcc-arm-none-eabi-5_4-2016q3/bin/arm-none-eabi-gcc`

Then, 

![From bartslinger.com](http://www.bartslinger.com/wp-content/uploads/2015/07/Screenshot-from-2015-07-04-211021.png)







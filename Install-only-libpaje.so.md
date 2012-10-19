**libpaje.so** has all the basic building blocks for creating a
program capable to read ([Paje trace
files](http://paje.sourceforge.net/download/publication/lang-paje.pdf)),
to simulate events and expose the data through a well-defined
Paje-aware interface. Here are the steps to build *libpaje.so* only.

### Depedencies

This package list is from a Linux Ubuntu 12.04 installation. Your
installation might have packages with different names. Adapt
accordingly, considering that you'll need git, cmake, a C/C++
compiler, and boost.

    sudo apt-get install git cmake build-essential libboost-dev

### Compile and Install

We recommend an out-of-source compilation:

     git clone git://github.com/schnorr/pajeng.git ;
     mkdir -p pajeng/build ;
     cd pajeng/build ;
     cmake -DPAJENG=OFF \
           -DPJ_DUMP=OFF \
           -DPJ_VALIDATE=OFF \
           -DPAJE_UTILS_LIBRARY=OFF \
           -DPAJE_LIBRARY=ON .. ;
     make ;
     make install

When you configure PajeNG, you may want to specify an installation
directory for all the PajeNG's binaries. You do that using cmake, like
this (supposing you are inside the build directory within PajeNG's
cloned repository and you want to install everything in /tmp/PajeNG/):

     cmake -DCMAKE_INSTALL_PREFIX=/tmp/PajeNG/ .. ;
     make ;
     make install

The contents of /tmp/PajeNG/ when PajeNG is configured with this command are:

    $ find /tmp/PajeNG/
    /tmp/PajeNG/
    /tmp/PajeNG/include
    /tmp/PajeNG/include/PajeEventDecoder.h
    /tmp/PajeNG/include/PajeSimulator.h
    /tmp/PajeNG/include/PajeEventDefinition.h
    /tmp/PajeNG/include/PajeObject.h
    /tmp/PajeNG/include/PajeData.h
    /tmp/PajeNG/include/PajeColor.h
    /tmp/PajeNG/include/PajeEntity.h
    /tmp/PajeNG/include/PajeComponent.h
    /tmp/PajeNG/include/PajeProtocols.h
    /tmp/PajeNG/include/PajeFileReader.h
    /tmp/PajeNG/include/PajeContainer.h
    /tmp/PajeNG/include/PajeEvent.h
    /tmp/PajeNG/include/PajeType.h
    /tmp/PajeNG/lib
    /tmp/PajeNG/lib/libpaje.so
    /tmp/PajeNG/lib/libpaje.so.1.0
    /tmp/PajeNG/lib/pkgconfig
    /tmp/PajeNG/lib/pkgconfig/libpaje.pc
    /tmp/PajeNG/lib/libpaje.so.1

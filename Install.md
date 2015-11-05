## PajeNG Installation Instructions

PajeNG (Paje Next Generation) is a re-implementation (in C++) and
direct heir of the well-known [Paje visualization
tool](http://paje.sf.net) for the analysis of execution traces (in the
[Paje File
Format](http://paje.sourceforge.net/download/publication/lang-paje.pdf))
through trace visualization (space/time view).  The tool is released
under the [GNU General Public Licence
3](http://www.gnu.org/licenses/gpl.html).  The PajeNG package is
composed of:

* the Paje library (libpaje.so)
* the space-time visualization interface ([[pajeng]])
* and associated tools ([[pj_dump]] and [[pj_validate]])

### Dependecies

This package list is from a Linux Ubuntu 12.04 installation. Your
installation might have packages with different names. Adapt
accordingly, considering that you'll need git, cmake, a C/C++
compiler, qt4 (with OpenGL support), boost and glut.

    sudo apt-get install git cmake build-essential libqt4-dev libboost-dev freeglut3-dev

### Compile and Install

We recommend an out-of-source compilation:

     git clone git://github.com/schnorr/pajeng.git ;
     mkdir -p pajeng/build ;
     cd pajeng/build ;
     cmake .. ;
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
    /tmp/PajeNG/include/PajeThreadReader.h
    /tmp/PajeNG/include/PajeFileReader.h
    /tmp/PajeNG/include/PajeContainer.h
    /tmp/PajeNG/include/PajeEvent.h
    /tmp/PajeNG/include/PajeType.h
    /tmp/PajeNG/bin
    /tmp/PajeNG/bin/pajeng
    /tmp/PajeNG/bin/pj_dump
    /tmp/PajeNG/bin/pj_validate
    /tmp/PajeNG/lib
    /tmp/PajeNG/lib/libpaje.so
    /tmp/PajeNG/lib/libpaje.so.1.0
    /tmp/PajeNG/lib/libpajeutils.so.1
    /tmp/PajeNG/lib/libpajeutils.so
    /tmp/PajeNG/lib/pkgconfig
    /tmp/PajeNG/lib/pkgconfig/libpajeutils.pc
    /tmp/PajeNG/lib/pkgconfig/libpaje.pc
    /tmp/PajeNG/lib/libpaje.so.1
    /tmp/PajeNG/lib/libpajeutils.so.1.0

Note the presence of **[[pajeng]]**, **[[pj_dump]]** and **[[pj_validate]]** binaries  that were installed.

### Test

There are some trace files in the *traces* directory of the cloned repository. To check if everything is working, you may pj_dump the contents of one of these files:

    $ pj_dump /path/to/cloned/pajeng/repository/traces/ms.trace
    Container, 0, 0, 0, 4.48514, 4.48514, 0
    Link, 0, 0-LINK4-HOST1, 0, 0, 0, G, 4, Tremblay
    Link, 0, 0-LINK4-HOST1, 0, 0, 0, G, 7, Bourassa
    Link, 0, 0-LINK4-HOST1, 0, 0, 0, G, 9, Jupiter
    Link, 0, 0-LINK4-HOST1, 0, 0, 0, G, 5, Ginette
    Event, 0, msmark, 0, start_send_tasks
    Event, 0, msmark, 3.4286, finish_send_tasks
    Link, 0, 0-HOST1-LINK4, 0, 0, 0, G, Fafard, 8
    Link, 0, 0-HOST1-LINK4, 0, 0, 0, G, Tremblay, 9
    (...)

To understand this output, take a look at [[pj_dump]] output description.

### Ubuntu cmake configuration problems

In some Ubuntu releases with an old version of cmake you might experience this error:

    CMake Error at CMakeLists.txt:18 (cmake_policy):
    Policy "CMP0050" is not known to this version of CMake.

That error prevents you from generating the makefiles. As a workaround, comment the line 18 of the `CMakeLists.txt` file.

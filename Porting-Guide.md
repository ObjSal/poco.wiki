The POCO C++ Libraries have been designed with portability in mind from the beginning -- as the original name C++ Portable Components implies. The libraries have been ported to a number of different operating systems, including all major Unix platforms, Windows, OpenVMS, QNX and VxWorks, although some ports are no longer regularly maintained.

Porting the POCO C++ Libraries to a new platform is not too hard, provided that the platform provides certain features:

  * A C++ compiler conforming to C++03. As or release 1.7.4, POCO does not use C++11 features, but this will change, so in the future a conforming C++11/14 compiler will be required.
  * Support for threads.
  * A filesystem API.
  * A Berkeley or POSIX Sockets API for the Net library.

Generally, the porting effort will be much easier if the target platform supports the POSIX APIs. In this case, only adaptions to the existing POSIX abstraction layer may be necessary. A Berkeley or POSIX Sockets API is a requirement, as the entire Net library is built on the concept of sockets.

Another issue to consider is the build system for the target. The porting effort will be easiest if the existing GNU Make-based or CMake based build systems can be used. If these cannot be used, then a platform specific build system must be used and projects and scripts for that build system must be created. Examples for such target platforms are Windows (here, Visual Studio project files are used, although CMake support is also available) and the VxWorks port.

 
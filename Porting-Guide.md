# Introduction

The POCO C++ Libraries have been designed with portability in mind from the beginning -- as the original name C++ Portable Components implies. The libraries have been ported to a number of different operating systems, including all major Unix platforms, Windows, OpenVMS, QNX and VxWorks, although some ports are no longer regularly maintained.

Porting the POCO C++ Libraries to a new platform is not too hard, provided that the platform provides certain features:

  * A C++ compiler conforming to C++03. As or release 1.7.4, POCO does not use C++11 features, but this will surely change, so in the future a conforming C++11/14 compiler will be required.
  * Support for threads and basic synchronization mechanisms (mutex and Windows-style event or POSIX-style condition variable).
  * A filesystem API.
  * A Berkeley or POSIX Sockets API for the Net library.

Generally, the porting effort will be much easier if the target platform supports the POSIX APIs. In this case, only adaptions to the existing POSIX abstraction layer may be necessary. A Berkeley or POSIX Sockets API is definite a requirement, as the entire Net library is built on the concept of sockets.

Another issue to consider is the build system for the target. The porting effort will be easiest if the existing GNU Make-based or CMake based build systems can be used. If these cannot be used, then a platform specific build system must be used and projects and scripts for that build system must be created. Examples for such target platforms are Windows (here, Visual Studio project files are used, although CMake support is also available) and the VxWorks port.

When porting the POCO C++ Libraries to a new platform, only a limited number of source files need to be changed. Most of the POCO source code is cross-platform, building on the platform abstraction layer implemented in the Foundation library.

# Affected Libraries

The following libraries need to be modified in order to support a new platform:

  * Foundation
  * XML
  * Util
  * Net

The necessary modifications are discussed in the following

## Foundation

The Foundation library contains the platform abstraction layer, which needs to be modified in order to support a new platform. Specifically, the following classed must be ported:
  
  * Poco::Debugger
  * Poco::DirectoryIterator
  * Poco::Environment
  * Poco::Event
  * Poco::FPEnvironment
  * Poco::FileStream, Poco::FileInputStream, Poco::FileOutputStream
  * Poco::File
  * Poco::LocalDateTime
  * Poco::LogFile
  * Poco::Mutex
  * Poco::NamedEvent
  * Poco::NamedMutex
  * Poco::Path
  * Poco::Pipe
  * Poco::Process
  * Poco::RWLock
  * Poco::Semaphore
  * Poco::SharedLibrary
  * Poco::SharedMemory
  * Poco::Thread
  * Poco::Timestamp
  * Poco::Timezone

Furthermore, the new platform must be declared in the Foundation/include/Poco/Platform.h header file.
A new platform identifier (POCO_OS_NEWRTOS) must be defined and given an unused number.
Furthermore, the new platform must be detected in the Platform.h header, either using platform-specific
identification macros (such as _WIN32), or a custom-defined macro defined during the build process (like POCO_VXWORKS).

If a new compiler is used, also the Foundation/include/Poco/Types.h file must be extended to include definitions of the fixed-sized integer types (Poco::UInt8, Poco::UInt16, etc.) specific to the compiler or toolchain.

Most of these classes have the platform-specific code factored out into separate source files for each platform.
The typical implementation pattern used is such that a class privately inherits from a platform-specific implementation class, which is declared and implemented in its own header and source file.
For example, for the Poco::Thread class, the common part is implemented in the Poco::Thread class, inheriting privately from the Poco::ThreadImpl class. Different implementations of the Poco::ThreadImpl class exist for different platforms.
There's one for Windows, using the WIN32 API, one for Windows Compact Embedded/CE, one using the POSIX Threads API and another one using the VxWorks taskLib API.
The header file Foundation/include/Poco/Thread.h declares the Poco::Thread class to be a private subclass of Poco::ThreadImpl. The Thread.h file will include the correct header file for each platform, using following code fragment:

    #if defined(POCO_OS_FAMILY_WINDOWS)
    #if defined(_WIN32_WCE)
    #include "Poco/Thread_WINCE.h"
    #else
    #include "Poco/Thread_WIN32.h"
    #endif
    #elif defined(POCO_VXWORKS)
    #include "Poco/Thread_VX.h"
    #else
    #include "Poco/Thread_POSIX.h"
    #endif

Each of the platform-specific headers contains a declaration of the ThreadImpl class specific for the respective platform.
Similarly, the Foundation/src/Thread.cpp source file will include the correct implementation file of the ThreadImpl class, using a similar code fragment:

    #if defined(POCO_OS_FAMILY_WINDOWS)
    #if defined(_WIN32_WCE)
    #include "Thread_WINCE.cpp"
    #else
    #include "Thread_WIN32.cpp"
    #endif
    #elif defined(POCO_VXWORKS)
    #include "Thread_VX.cpp"
    #else
    #include "Thread_POSIX.cpp"
    #endif


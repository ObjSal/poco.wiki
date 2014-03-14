## POCO C++ Libraries Development Roadmap


### Release 1.4.7 (2014-04-28)

This is (now really) the final release of the 1.4 series. Bugfixes, some minor new features (PBKDF2) as well as updating embedded sqlite and zlib to their latest releases. Visual Studio 2013 and Windows Embedded Compact 2013 support.


### Release 1.5.2 (2013-09-16)

This release fixes the known issues in 1.5.1 and adds some optimizations.


### <a href="https://github.com/pocoproject/poco/issues?milestone=7">Release 1.5.3 (2014-05-12)</a>

This release fixes the known issues in 1.5.2, revamps test and build system. Some minor new features (PBKDF2) as well as updating embedded sqlite and zlib to their latest releases. Visual Studio 2013 and Windows Embedded Compact 2013 support.


### <a href="https://github.com/pocoproject/poco/issues?milestone=6">Release 1.6.0 (2014-10-06)</a>

Stable release after 1.5 development releases testing and bugfixes.


### <a href="https://github.com/pocoproject/poco/issues?milestone=4">Release 2.0.0 (2015-xx-xx)</a>

- Major restructuring/cleanup.
- Alignment with C++11.
- Remove all POCO features that duplicate/replace C++11 features.
- Remove all raw pointers from interfaces

As a result this will only work with C++11 compliant compilers, so the last 1.x release will be supported for some time in parallel.
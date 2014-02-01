## POCO C++ Libraries Development Roadmap


### Release 1.4.6 (2013-01-28)

This is the final release of the 1.4 series. Bugfixes, as well as updating embedded sqlite and zlib to their latest releases.


### Release 1.5.1 (2012-12-17)

This release fixes the known issues in 1.5.0 and adds some optimizations.


### Release 1.5.2 (2013-09-16)

This release fixes the known issues in 1.5.1 and adds some optimizations.


### <a href="https://github.com/pocoproject/poco/issues?milestone=7">Release 1.5.3 (2014-02-17)</a>

This release fixes the known issues in 1.5.2, revamps test and build system.


### <a href="https://github.com/pocoproject/poco/issues?milestone=6">Release 1.6.0 (2014-04-21)</a>

Stable release after 1.5 development releases testing and bugfixes.


### <a href="https://github.com/pocoproject/poco/issues?milestone=4">Release 2.0.0 (2014-07-21)</a>

- Major restructuring/cleanup.
- Alignment with C++11.
- Remove all POCO features that duplicate/replace C++11 features.
- Remove all raw pointers from interfaces

As a result this will only work with C++11 compliant compilers, so the last 1.x release will be supported for some time in parallel.
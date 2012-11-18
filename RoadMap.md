## POCO C++ Libraries Development Roadmap


### Release 1.4.5 (2012-11-19)

This is a maintenance/bugfix release fixing the bugs reported for 1.4.4.


### Release 1.4.6 (2013-01-28)

This is the final release of the 1.4 series. Bugfixes, as well as updating embedded sqlite and zlib to their latest releases.


### Release 1.5.1 (2012-12-17)

This release fixes the known issues in 1.5.0


### Release 1.6.0 (2013-03-04)

Stable release after 1.5 development releases testing and bugfixes.


### Release 2.0.0 (2013-10-07)

- Major restructuring/cleanup.
- Alignment with C++11.
- Remove all POCO features that duplicate/replace C++11 features.
- Remove all raw pointers from interfaces

As a result this will only work with C++11 compliant compilers, so the last 1.x release will be supported for some time in parallel.

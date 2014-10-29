## POCO C++ Libraries Development Roadmap


### Release 1.4.7 (2014-10-22, done)

This is (now really) the final release of the 1.4 series. Bugfixes, some minor new features (PBKDF2) as well as updating embedded sqlite and zlib to their latest releases. Visual Studio 2013 and Windows Embedded Compact 2013 support.


### <a href="https://github.com/pocoproject/poco/issues?milestone=9">Release 1.5.4 (2014-10-22, done)</a>

This release fixes issues found in 1.5.3. Last 1.5.x release before 1.6.0


### <a href="https://github.com/pocoproject/poco/issues?milestone=6">Release 1.6.0 (2014-12-22)</a>

Stable release after 1.5 development releases testing and bugfixes.
Will include final Crypto_Win and NetSSL_Win libraries (via GitHub).


### <a href="https://github.com/pocoproject/poco/issues?milestone=4">Release 2.0.0 (2015-02-21)</a>

- Major restructuring/cleanup.
- Alignment with C++11.
- Remove all POCO features that duplicate/replace C++11 features.
- Remove all raw pointers from interfaces

As a result this will only work with C++11 compliant compilers, so the last 1.x release will be supported for some time in parallel.

See [[POCO 2.0]]
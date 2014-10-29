Plans and ideas for POCO 2.0. This is a work in progress.

The general goal for POCO 2.0 is to use as many C++1x features as possible, while still maintaining a good degree of backwards compatibility. We may sacrifice some backwards compatibility, but it should be possible to bring existing code based on 1.x to 2.0 without too much effort.

* POCO 2.0 will require a compiler supporting most of C++11. Minimum supported compilers will be Visual C++ 2012, GCC 4.8, Clang 3.3.
* Implement Poco::SharedPtr using std::shared_ptr, providing backwards compatibility, but still making it possible to mix them, and use with std::weak_ptr.
* Make Poco::Thread, Poco::BasicEvent, Poco::Util::Timer, etc. usable with functors (lambdas).
* Implement Poco::Thread in terms of std::thread. Same for thread synchronization classes.
* Obvious things like move ctor and assignment operator.

Furthermore, a few more things need to be done, but this will be done after the 2.0 release, in order to
not delay the 2.0 release any longer.

* Make the DOM API in the PocoXML library use Poco::AutoPtr consistently. This will certainly break backwards compatibility, but the existing design needs to change.
* Maybe split up the Foundation library into smaller pieces. E.g., logging stuff could go into a separate library.

The current (June 2014) plan is to create a new branch ("develop2") based on develop for initial development, and at some point merge back to develop and continue there.
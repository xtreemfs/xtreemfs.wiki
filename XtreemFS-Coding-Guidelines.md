Please follow the rules in this guide when modifying XtreemFS code. These rules are designed to allow several developers to work on XtreemFS while maintaining a clean, common code base.

## Repository Layout

* `bin/`  
  Scripts for building, installing and controlling XtreemFS, e.g. xctl or pbrpcgen.

* `contrib/`  
  Utilities and tools which are not part of the core system. Contributions by third-party developers.

* `cpp/`  
  XtreemFS client (in C++), libxtreemfs, FUSE and CbFS client.

    * `cpp/include/`  
      Header files (.h).

    * `cpp/src/`  
      Source files (.cpp).

    * `cpp/thirdparty/`  
      Third party libraries that need to be bundled with the client, e.g. protobuf.

* `doc/`  
  Developer and end-user documentation.

* `interface/`  
  Protobuf definition of the XtreemFS protocol.

* `java/`  

    * `java/foundation/`  
      XtreemFS base utilities, also used by other projects (BabuDB, flease). Source and unit tests.

    * `java/lib/`  
      Thrid-party libraries used in XtreemFS servers.

    * `java/pbrpcgen/`  
      Protobuf plugin to generate Java an C++ code.

    * `java/servers/`  
      Servers (DIR, MRC, OSD) in Java. Sources and unit tests.

* `man/`  
  Linux (and other Unix platforms) man-pages for client and utilities.

* `packaging/`  
  Packaging-related scripts and documents, e.g. for the openSUSE build service.

* `tests/`  
  Tests executed by xctl autotests.

## Master and Branches

Development should be done in a personal branch in git. The branch name should start with the username: `username-branch_name`, e.g. `bjoern-cool_new_feature`.

## Merging a Branch into master

By now we use the Github "Pull Request" feature for reviews and for merging branches into the master.

## Commit messages

Should have the following format: `<component>: Changes`

Components can be: **bin, client, docs, etc, foundation, servers, interface, packaging, tests**

Example: `client: Added new cool feature (fixes issue #0)`.

## Git

* Commit messages word wrapping:

  > In my opinion (Michael), there's no need for hard word-wrapping. For example, Google Code fails to parse the first sentence of the commit message as description in the "Changes" view if the sentence is hard-wrapped.
  > 
  > Eclipse users, please disable the default: Window -> Preferences -> Team -> Git -> Commit Dialog -> [ ] Hard-wrap commit messages


## Coding Conventions

* Java code must follow the [Java Coding Conventions](http://www.oracle.com/technetwork/java/codeconv-138413.html). We use four characters for indentation. Don’t use tabs anywhere in your code.

* C++ code must follow the [Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml). Please use `bin/cpplint.py` to lint your C++ code.

### General Coding Conventions

* time duration variables include their respective time unit in the variable name e.g., `sleep_interval_ms`
Allowed time units are: `_s`, `_ms`, `_ns`, `_m` (minutes), <TO BE COMPLETED>

## Google C++ Style Guide Addendum:

### Exceptions to the Guide:

* File names: Use .cpp for source files.

* Exceptions: Exceptions are allowed if the developer is aware of the consequences. However, Exception Specifications (`throw(...)` in function declarations) should not be used as the compiler does not check if every caller does handle the exceptions and even worse, not specified exceptions are not thrown at all.

* Namespaces: `using namespace` is allowed inside source (!) files to improve the readability of the code.

* Boost: The set of allowed functions is not limited.

### Specifications of Guide rules:

* Pointer Expressions: Use `char* c` (and not `char *c`)

* Formatting, Vertical Whitespace: Use blank lines between declarations in .h files.

* Include Order:

    * boost Libraries belong to the C++ libs include block

    * xtreemfs/*, rpc/* and libxtreemfs/* all belong to the same block.
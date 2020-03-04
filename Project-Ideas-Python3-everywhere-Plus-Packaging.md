Remove legacy Python code - Support latest Python 3.x - Improve 3rd party package provisioning
==============================================================================================

ScanCode has been ported on Python 3 but still supports Python 2.7.  The goal of
this project is to remove all the code that provides Python 2-specific support.

In addition, the way we deal with 3rd party packages needs to be refactored: today
we embed a copy of all our third-party dependencies as pre-built wheels in the
ScanCode repository. This creates some problems:

- we supported Python 2 and now support Python 3.6. Each version may need a
  pre-built wheel if there is native code. With 3.7, 3.8 nd beyond this means
  creating and storing in the ScanCode git repo 4 variants for each dependency.

- we support Windows, Linux, macOS and possibly FreeBSD each with some
  possible architecture variants. For each of these we are storing a variant for
  each of the Python versions above.

This creates way too many wheels that end up making ScanCode checkouts and
tarballs too big. We need to define a new improved way to handle thrid-party
dependencies including:

1. make the build automation more prominent  
2. ensure secured pinning of wheel versions and actual files (e.g. using checksums)
3. do not bundle these wheels anymore.


* **Level**
   * Advanced
* **Tech**
   * Python, build scripts, packaging
* **URLS**
   * https://github.com/nexB/scancode-toolkit/issues/295
* **Mentors** 
   * @majurg https://github.com/majurg
   * @pombredanne https://github.com/pombredanne
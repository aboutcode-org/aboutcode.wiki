Create Linux distros and FreeBSD packages for ScanCode
======================================================

The goal of this project is to ensure that we have proper packages for Linux
distros and FreeBSD for ScanCode.

The first step is to debundle pre-built binaries that exist in ScanCode such
that they come either from system-packages or pre-built Python wheels. This
covers libarchive, libmagic and a few other native libraries and has been
recently completed.

The next step is to ensure that all the dependencies from ScanCode are also
available as distro packages.

The last step is to create proper distro packages for RPM, Debian, FreeBSD and
as many other distros such as Nix and GUIX, Alpine, Arch and Gentoo (and possibly
also AppImage.org packages and Docker images) and submit these package to the distros.

As a bonus, the same could then be done for AboutCode toolkit and TraceCode.

This requires a good understanding of packaging and Python.

- **Level**
    - Intermediate to Advanced
- **Tech**
    - Python, Linux, C/C++ for native code
- **URLS**
    - https://github.com/nexB/scancode-toolkit/issues/487
    - https://github.com/nexB/scancode-toolkit/issues/469
- **Mentor** 
    - @pombredanne https://github.com/pombredanne

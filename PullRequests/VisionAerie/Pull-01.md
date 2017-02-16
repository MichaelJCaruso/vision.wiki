# Ports of release 8.0 to the Mac, Solaris-x86, and Visual Studio 2015.

A pull request that:

- brings release 8.0 to MacOS Sierra.
- brings release 8.0 to the Intel version of Solaris 11.3.
- insures that this version of 8.0 builds successfully on Windows 10 using Visual Studio 2015 (the community edition).

Significant changes include:

- updates to the Solaris code base to use Solaris' platform independent atomic memory operations.
- updates to the Linux and Solaris code base to prefer the use of the DCE compliant libuuid UUID generator where available.
- changes to our Visual Studio project files that allow Vision to be built directly from the directory structure found in this repository instead of first needing to rearrange that structure (project files now go to the code instead of requiring that the code first go the project files).
- many, but far from all, of the changes needed to update this code to play well with newer (and in some cases, buggier) versions of the C++ compiler and libraries.

Not included in this pull request is the integration of these changes into release 8.1; however, a git-based integration that does that has been successfully prototyped.  That prototype also gives us a simple transition to git-branch based development and release work-flows but that's a subject for future pull requests :-) 
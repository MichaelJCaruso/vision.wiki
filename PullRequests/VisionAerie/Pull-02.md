# The Mac Port plus the Vision Editor for Solaris and the Mac (plus a couple of extras) 

A pull request that subsumes pull request #1 (vision-dbms/vision#9), bringing:

- a working version of the Vision Editor to Solaris and the Mac.
- incremental improvements that simplify the deployment and use of Vision databases and improve the reliability of 'visionBuilder'.

As noted above, this pull request is a super-set of pull request #1 (vision-dbms/vision#9) so merging the changes from this request will also merge all changes from that request as well.

First the incremental improvements:

- Commit d1002af makes the creation and maintenance of NDF.OSDPATH files unnecessary for our default database directory organization.  In particular, when an NDF resides in the same directory as the object spaces it references, Vision and its associated tools will look for object spaces in that directory unless explicitly told to look elsewhere (by an NDF.OSDPATH file, of course).
- Commit 21ce65e fixes a race condition in VLINK-CC's handling of auditshell compilations that resulted in errors when parallel makes were run in directories containing multiple build targets (currently an issue for Solaris x86 but potentially a problem elsewhere).

And now the good (and substantial) stuff, along with a caveat:

- The Vision ASCII editor (the frontend) now compiles and runs on all of our 'nix/'nux platforms (Linux/Solaris/Mac).  Because it does, the 'local_projects.dat' file now specfies that  'visionBuilder' build it on those platforms as well.
- On Linux and the Mac, the frontend now properly resizes itself when the terminal window in which it is running is resized.  This capability is made possible by a bit of elbow grease and 'ncurses', the default version of the 'curses' library on those platforms.  While technically possible, resizing does not work on Solaris which uses a different and older version of 'curses'.
- On the technical level, the entire code base of the front-end has been modernized to be acceptable to the C++ compilers now used to build it on all platforms.  A major implication of this is that the front-end can make use of our standard libraries, which it now does by linking against V for its standard operating system interfaces and C++ classes.
- A caveat to all of this is that, while the entire frontend code base compiles, its 'editor' functionality is the only thing it does that should be expected to work (subject, of course, to additional testing).

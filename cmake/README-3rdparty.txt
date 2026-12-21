OneLuaPro - third-party DLL folder (lib\3rdparty)
=================================================

This folder is intentionally (almost) empty.

lua.exe puts this folder in FRONT of PATH for its own process (and child
processes) at startup. The search order is: this folder first, then PATH.
DLLs placed here are found by all Lua modules, and they take precedence over
DLLs of the same name elsewhere on PATH. Nothing is changed system-wide.

Use it for runtime libraries that OneLuaPro does not ship itself. Copying a
DLL here is a deliberate choice: it is the version OneLuaPro was tested with,
and it wins over whatever an installer put on PATH.

A DLL in this folder is used for the WHOLE process. Another component that
expects its own copy of a DLL with the same name gets the one from this
folder instead. Example: a libiomp5md.dll of the Intel MKL placed here is
also used by software that was built with another oneAPI version. So only
put DLLs here that are meant for everything that runs in lua.exe.


Oracle Instant Client (for luasql.oci8)
---------------------------------------

The Oracle driver luasql.oci8 needs the Oracle Instant Client runtime, which
is not part of OneLuaPro.

1. Download "Basic" or "Basic Light" (64-bit, version 23) from
   https://www.oracle.com/database/technologies/instant-client/winx64-64-downloads.html
   and unpack the ZIP file.

2. Copy all DLL files (*.dll) from the unpacked folder into this folder.
   (Tested with Instant Client Basic Light 23.26. For that package, only
   four DLLs are needed for the plain driver: oci.dll, oraociicus.dll,
   orannz.dll and legacy.dll. Copying all of them avoids missing one and
   works for both packages.)

Alternatively, leave this folder empty and use an Oracle client from PATH:
an Instant Client folder, or the BIN folder of a full Oracle home (database
or full client installation). Files in this folder win if both exist.

Use ONE Oracle client per process: either the Instant Client in this folder,
or your own Oracle home (its BIN folder on PATH) with no Oracle DLLs in this
folder. Both together, e.g. the ODBC driver "Oracle in <home>" (SQORA32.DLL)
next to the Instant Client in this folder, mix the DLLs of two clients and
fail with Windows error 1114 ("A dynamic link library (DLL) initialization
routine failed"). With this folder empty and the home's BIN folder on PATH,
the ODBC driver and luasql.oci8 work together in one process.


Requirements and troubleshooting
--------------------------------

- 64-bit only. The Instant Client must match the bitness of OneLuaPro (x64).
- Instant Client 23 does not support Windows 7.
- oci.dll needs the Microsoft Visual C++ runtime (VCRUNTIME140.dll). If it is
  missing, install the "Microsoft Visual C++ Redistributable" for x64.
- require "luasql.oci8" fails with "module not found" or with a message about
  oci.dll: the Instant Client files are not found. Check the file names and
  that this folder is "lib\3rdparty" next to "bin".
- The Oracle ODBC driver (SQORA32.DLL) fails with Windows error 1114 while
  Oracle DLLs are in this folder: two Oracle clients are mixed. Remove the
  Oracle DLLs from this folder and put the BIN folder of the Oracle home on
  PATH (see above).
- Connecting fails with ORA-28041 or with an empty error message: some DLLs
  of the Instant Client are missing. Copy all *.dll files, not only oci.dll.


License
-------

The Oracle files are not part of OneLuaPro and are not covered by its
license. They are subject to the "Oracle Free Distribution, Hosting, and Use
Terms and Conditions" that come with the download (file *_LICENSE in the ZIP
file). If you pass the DLLs on to others, include that license file.

This is the set of tools used during the wxPython build process that 
were formerly hosted at https://wxpython.org/Phoenix/tools/.  They were 
moved here to have them hosted by GitHub pages.

The cairo DLLs and headers bundled with wxPython on Windows are attached
to this repo's releases. They are built and published by the
"Build MSW cairo" workflow (.github/workflows/build-msw-cairo.yml).

Linux builds of doxygen (x86_64 or arm64) are built by the "Build
Doxygen" workflow (.github/workflows/build-doxygen.yml), which can upload
them to an existing release of this repo.

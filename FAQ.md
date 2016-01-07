### Which version of premake is needed?
Premake version 5 or greater is needed.
### Is Recast using the STL (StandardTemplateLibrary)?
No.
### Is Recast using C++ exceptions?
No.
### What are RecastDemo's dependancies?
SDL 2, OpenGL, and GLU
### How is recast allocating memory?
Recast is using a central allocation function called rcAlloc(). The default implementation is using rcAllocDefault which is using malloc. Using a different memory allocator is consequently easy. 
### Is Recast doing any logging?
Yes and no: recast provides a log function through the "rcContext": ctx->log(...);. 
There are currently 3 levels: progress, warning, error. 
If logging is enabled, the context calls the doLog() virtual function which is empty by default. 

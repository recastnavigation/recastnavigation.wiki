### Which version of premake is needed ?
Premake version 4 or upper is needed.
### Is Recast using the STL (StandardTemplateLibrary) ?
No.
### Is Recast using C++ exceptions ?
No.
### Which are RecastDemo dependancies ?
Mainly SDL 1.2 and openGL
### How is recast allocating memory ?
Recast is using a central allocation function called rcAlloc(). The default implementation is using rcAllocDefault which is using malloc. Using a different memory allocator is consequently easy. 
### Is Recast doing any log ?
Yes and no: recast provides a log function through the "rcContext": ctx->log(...);. 
There are currently 3 levels: progress, warning, error. 
If log enabled, the context calls the doLog() virtual function which is empty per default. 


1. Binary files such as object files and the executable must be written to a separate directory to avoid polluting the directory containing the source code. (I do know about .gitignore and other means for hiding selected files; other suggestions are welcome but so far these do not work well for me).

2. A version control commit identifier must be embedded in the source code so that it can be displayed at runtime. This embedding must be automated such that the identifier is written only if a source code file has been updated. This requirement is to ensure that an "up to date" source code directory does not trigger a re-build. This seems like a simple and common requirement, but I found it very difficult to implement in a way that is compatible both with Visual Studio's proprietary build system and with a Makefile.

3. 
### Design of the build system

This page is a how-to. See [build design wiki page](Design-of-Makefiles-and-Visual-Studio-project-build) for background on why things work this way.

### Building under Visual Studio on Windows

You can use the [free edition of Visual Studio](https://visualstudio.microsoft.com/downloads/). Open the `muscle.sln` solution file, select `Release` build on the `x64` platform and select Build Solution (F7).

At the time of writing I'm using Microsoft Visual Studio Community 2022 v17.0.4, this is likely to change as updates to VS are released. Generally the project imports seamlessly into new releases. Everything in the project is pretty standard for a C++ console project, except for a pre-build step which embeds git version information into the executable so that it can be displayed at runtime. This step checks whether [Cygwin](https://www.cygwin.com/) is installed. If Cygwin is found, then the git version in `gitver.txt` is updated.

### Building under Linux

Change to the `src/` directory and run `make`. The Makefile requires that g++, make and git are installed.

### Building under OSX

Change to the `src/` directory and run `make`. The Makefile requires that gcc v11, make and git are installed. Note that in recent releases of OSX, "gcc" is an alias for clang. You must install genuine gcc v11 and its OpenMP library; currently `brew install gcc` does this.

### Building for Linux using a github workflow

See [build_linux.yml](https://github.com/rcedgar/muscle/blob/main/.github/workflows/build_linux.yml). You can run this workflow under the Actions tab in github.

### Building for OSX using a github workflow

See [build_osx.yml](https://github.com/rcedgar/muscle/blob/main/.github/workflows/build_osx.yml). You can run this workflow under the Actions tab in github.

### Building for Windows using a github workflow

See [build_windows.yml](https://github.com/rcedgar/muscle/blob/main/.github/workflows/build_windows.yml). You can run this workflow under the Actions tab in github.

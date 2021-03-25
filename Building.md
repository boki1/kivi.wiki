Build instructions
================
**NB:** Building the project will **only make it available** to run. In order to actually use the built system, there are additional tools you will need to execute. Check the using-it paragraph for more details.

**NB:** Before `build.sh` always use `clear.sh`.

Requirements 
-------------
In order to successfully build the project you will need to following programs, tools and libraries available on your system.
* [C++ compiler](https://github.com/gcc-mirror/gcc)
* [GNU Bison](https://github.com/akimd/bison)
* [re2c](https://github.com/skvadrik/re2c)
* [Graphviz](https://graphviz.org/)

Building
--------
In the root directory of the project are placed some shell scripts which are meant to help users with using the project. The one used for building is called `build.sh`. After running it default parameters will be assigned and the project will be build.


Using it
-------------
There are a couple of options of using the program after successfully building it. They all have different use cases and associate building options (yes, you should know how you are going to use the program before building it).

Each variant has a shell script associated with it (e.g. `debug.sh`). Here is the list:
* **regular/stable build**
* **debug**\
      - This builds with default parameters.\
      - It performs no optimizations on the implementation and outputs some additional information, normally used for debugging.\
      - The built program can be used to compile actual source files.
      - This mode (and its associated script) accept additional parameters such as: `--visualize-parser`, `--log-output={filename}`, `--help`, etc.
* **test**\
      - This enables additional info for testing.\
      - Performs all tests on the code base and outputs some results.

**NB:** If `clear.sh` is executed, there is no need for `build.sh`. Calling only the concrete script for running will build the project with its specific parameters. 

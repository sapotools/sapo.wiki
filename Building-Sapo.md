In order to compile the source code, the following packages are required:

* a C++14-compatible compiler
* <a href="https://cmake.org/">cmake</a> (version>=3.6)
* <a href="https://www.gnu.org/software/make/">make</a>
* <a href="https://github.com/westes/flex">Flex</a> (version >=2.6.3)
* <a href="https://www.gnu.org/software/bison/manual">Bison</a>
* <a href="https://gmplib.org">GNU Multi-Precision Library</a>
* <a href="https://www.gnu.org/software/glpk/">GLPK</a> (version >=5.0)

### Downloading and Compiling Sapo

Once all the required packages have been installed, download and build Sapo by using the following commands:

```sh
git clone https://github.com/dreossi/sapo
cd sapo
cmake .
make
```

This generates the executable `./bin/sapo` which supports multi-threading even though 
[it only runs one thread by default](Stand-alone-Application.md).

If you prefer to compile plain sequential code, then replace the last two lines of
above instructions by

```sh
cmake -DTHREADED_VERSION:BOOL=FALSE .
make
```

## Testing Sapo

In order to test whether Sapo is properly working in your system, please call from 
the command line:

```
make test
```

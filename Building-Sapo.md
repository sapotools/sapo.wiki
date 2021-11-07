In order to compile the source code, the following packages are required:

- a C++11-compatible compiler
- <a href="https://cmake.org/">cmake</a> (version>=3.6)
- <a href="https://www.gnu.org/software/make/">make</a>
- <a href="https://www.freedesktop.org/wiki/Software/pkg-config/">pkg-config</a>
- <a href="https://github.com/westes/flex">Flex</a> (version >=2.6.3)
- <a href="https://www.gnu.org/software/bison/manual">Bison</a>
- <a href="http://www.ginac.de/CLN/">CLN</a> (version>=1.3.6)
- <a href="http://www.ginac.de/">GiNaC</a> (version>=1.7.8)
- <a href="https://www.gnu.org/software/glpk/">GLPK</a> (version >=5.0)

### Downloading and Compiling Sapo

Once all the required packages have been installed, download and build Sapo by using the following commands:

```sh
git clone https://github.com/dreossi/sapo
cd sapo
cmake .
make
```

This generates the executable `./bin/sapo`.

## Testing Sapo

In order to test whether Sapo is properly working in your system, please call from 
the command line:

```
make test
```

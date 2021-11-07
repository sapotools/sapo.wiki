The Sapo stand-alone application `sapo` accepts input in the
[SIL file format](Sapo-Input-Language) from either the standard input or a file.

Users can execute `sapo` by either passing the path of the input file, as in

```sh
./bin/sapo path/to/file.sil
```

or without any argument. In the latter case, the tool reads its input from 
standard input.

```sh
cat path/to/file.sil | ./bin/sapo
```

The outputs, which are always written on standard output, can be also presented
in JSON format by using the executable `-j` flag.

```sh
./bin/sapo -j path/to/file.sil
```

In order to have more pieces of information about the output format, refer to
[this document](Sapo-Output-Formats.md).

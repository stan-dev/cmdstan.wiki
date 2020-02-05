In CmdStan, the program `bin/stanc` is the Stan-to-C++ compiler.
As of release 2.22, this compiler is  written in OCaml and is distributed as a pre-built binary
and is referred to as "stanc3", to distinguish it from the previous compiler, now
referred to as "stanc2".
The stanc3 compiler is intended to be fully backwards compatible with the existing Stan language and should accept all models that compile under the stanc2 compiler.

The stanc3 compiler has its own repository https://github.com/stan-dev/stanc3.
The stanc2 compiler is part of the core Stan C++ library.
In release 2.22 stanc3 is the default compiler, however stanc2 is still available.
It will be removed in the future, but for now is it included primarily for the purpose of
troubleshooting the stanc3 compiler.

## Command line options for stanc3

```
Usage: stanc [option] ... <model_file.stan>
  --debug-lex                      For debugging purposes: print the lexer actions
  --debug-parse                    For debugging purposes: print the parser actions
  --debug-ast                      For debugging purposes: print the undecorated AST, before semantic checking
  --debug-decorated-ast            For debugging purposes: print the decorated AST, after semantic checking
  --debug-generate-data            For debugging purposes: generate a mock dataset to run the model on
  --debug-mir                      For debugging purposes: print the MIR as an S-expression.
  --debug-mir-pretty               For debugging purposes: pretty-print the MIR.
  --debug-optimized-mir            For debugging purposes: print the MIR after it's been optimized. Only has an effect when optimizations are turned on.
  --debug-optimized-mir-pretty     For debugging purposes: pretty print the MIR after it's been optimized. Only has an effect when optimizations are turned on.
  --debug-transformed-mir          For debugging purposes: print the MIR after the backend has transformed it.
  --debug-transformed-mir-pretty   For debugging purposes: pretty print the MIR after the backend has transformed it.
  --dump-stan-math-signatures Dump out the list of supported type signatures for Stan Math backend.
  --warn-uninitialized             Emit warnings about uninitialized variables to stderr. Currently an experimental feature.
  --auto-format                    Pretty prints the program to the console
  --print-canonical                Prints the canonicalized program to the console
  --version                        Display stanc version number
  --name                           Take a string to set the model name (default = "$model_filename_model")
  --O                              Allow the compiler to apply all optimizations to the Stan code.WARNING: This is currently an experimental feature!
  --o                              Take the path to an output file for generated C++ code (default = "$name.hpp")
  --print-cpp                      If set, output the generated C++ Stan model class to stdout.
  --allow_undefined                Do not fail if a function is declared but not defined
  --include_paths                  Takes a comma-separated list of directories that may contain a file in an #include directive (default = "")
  --use-opencl                     If set, try to use matrix_cl signatures.
  -help                            Display this list of options
  --help                           Display this list of options
```


## Building `bin/stanc` using stanc2

By default, the CmdStan makefile builds `bin/stanc` using the stanc3 compiler.
To use the stan2 compiler instead, first remove the existing `bin/stanc` file, then run `make` specifying `STANC2=TRUE`:

```
> make STANC2=TRUE bin/stanc
```


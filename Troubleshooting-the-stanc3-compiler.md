In CmdStan, the program `bin/stanc` is the Stan-to-C++ compiler.
As of release 2.22, this compiler is  written in OCaml and is distributed as a pre-built binary
and is referred to as "stanc3", to distinguish it from the previous compiler, now
referred to as "stanc2".
The stanc3 compiler is intended to be fully backwards compatible with the existing Stan language and should accept all models that compile under the stanc2 compiler.

The stanc3 compiler has its own repository https://github.com/stan-dev/stanc3.
The stanc2 compiler is part of the core Stan C++ library.
In release 2.22 stanc3 is the default compiler but stanc2 is still available; in some future release it will
be removed.

To create `bin/stanc`, run `make`.  By default, this downloads the latest version of the stanc3 compiler.

On Linux and Mac systems:
```
> make bin/stanc
```
On Windows:
```
> make bin/stanc.exe
```

To use the stan2 compiler instead, first remove the existing `bin/stanc` file, then run `make` specifying `STANC2=TRUE`:

```
> make STANC2=TRUE bin/stanc
```


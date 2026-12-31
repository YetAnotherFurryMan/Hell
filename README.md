# Hell

**Hell** is a yet another implementation of language FORTH following the [standard](forth-standard.org). The project has a few parts that are kept as independent from each other as possible.

## Let's burn!

So, you wanna play with **Hell**? Nice to meet you!

```bash
 # Build the project
 make

 # Run
 ./build/hell
```

This project uses GNU Makefile as the main build system, so to make it you just `make` it. You can also enable some aggressive optimizations by doing `make RELEASE=yes`.
The executable will appear in the newly created `build/` directory. As the build output there will be following files:
 - `build/hell` - the main executable that does everything
 - `build/hellfc` - Hell FORTH compiler, it compiles the FORTH code into HellVM byte-code
 - `build/hellac` - Hella compiler, it compiles the Hella code into HellVM byte-code
 - `build/hellvm` - HellVM, it executes the byte-code
 - `build/libhellforth.a` - Hell FORTH library (FORTH frontend)
 - `build/libhellvm.a` - HellVM library, the back-end
 - `build/libhella.a` - Hella library (a human-readable HellVM byte-code representation front-end)

If you intent to use the libraries you may find the headers helpful, they also contain documentation:
 - `include/hell/forth.h` - for Hell FORTH library
 - `include/hell/hella.h` - for Hella library
 - `include/hell/vm.h` - for HellVM library

Also, if you wanna play really hard, you may need documentation:
 - `docs/HellISA.md` - the HellVM byte-code documentation, it also uses Hella
 - `docs/hell.md` - the docs for the `hell` program
 - `docs/hellfc.md` - the docs for the `hellfc` program
 - `docs/hellac.md` - the docs for the `hellac` program
 - `docs/hellvm.md` - the docs for the `hellvm` program

## Wanna help?

If so, I'm already grateful!

If you spot a bug, please, report it in the issues. If you want to write some code, please, open an issue with what you want to change, I will look at it and we may talk. I just don't want to reject your hard work, and there are things I want to write myself. You may use AI, but remember, it's **YOU** responsible for it.

## This project is in alpha stage!

Well, it's alpha version. It will not work. It will lack basic features. It will be painful. It will break.

When beta? I think that when the CORE module will be implemented this project will move into beta stage.

Make sure you have a C compiler installed (Capri looks for GCC by default).
- To compile a file, simply run `capri path/to/file.cpr -s path/to/stl/`
- For directories, turn on the `-d` (`--dir`) flag: `capri -d path/to/dir/ -s path/to/stl/`
- To change the output path, use `-o` (`--out`): `capri path/to/file.cpr -o path/to/out.o -s path/to/stl/`
- To specify what C compiler is used, use `-b` (`--backend`): `capri -b clang -s path/to/stl/ path/to/file.cpr` \
\
Run `capri -h` for more help.

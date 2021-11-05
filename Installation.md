To install Capri, you can either compile it yourself or download a precompiled binary.
## Compiling from Source
1. First, make sure you have [Stack](https://docs.haskellstack.org/en/stable/README/#how-to-install) and [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installed.
2. Afterwards, clone the repository with `git clone https://github.com/05st/capri`, change directories (`cd capri`), and run `stack build`. Stack will automatically take care of installing GHC in an isolated location if it isn't already installed.
3. The resulting binary can be found under `.stack-work/dist/<something>/build/capri-exe/`.
## Downloading Precompiled Binaries
Check the [releases](https://github.com/05st/capri/releases) page for the latest precompiled binaries.
## Installing the Standard Library
Clone the repository and find the `stl` directory. Copy that anywhere you'd like, you will need to pass the path to that directory when using the compiler. In the future, this will most likely come packaged with the binary.

To install Juno, you can either compile it yourself or download a precompiled binary.
## Compiling from Source
1. First, make sure you have [Stack](https://docs.haskellstack.org/en/stable/README/#how-to-install) and [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installed.
2. Afterwards, clone the repository with `git clone https://github.com/05st/juno`, change directories (`cd juno`), and run `stack build`. Stack will automatically take care of installing GHC in an isolated location if it isn't already installed.
3. The resulting binary can be found under `.stack-work/dist/<something>/build/juno-exe/`.
## Downloading Precompiled Binaries
Check the [releases](https://github.com/05st/juno/releases) page for the latest precompiled binaries.
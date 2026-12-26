# Installing WANDA

*Most of this file was written by Claude Code (Anthropic's AI coding assistant).*

WANDA runs on Linux (x86-64). The `Makefile` also has rules for macOS; see below.
If you have Docker, you can use that instead; see the last section.

## Linux

### Requirements

To build WANDA you need `make` and a C++ compiler (`g++`) with the static version of the
C++ standard library. On Ubuntu or Debian, these are installed by:

    sudo apt install build-essential

On some other distributions, the static libraries are separate packages (on Fedora:
`glibc-static` and `libstdc++-static`).

WANDA also needs a SAT solver, and preferably a first-order termination prover. Any programs with
the right interface can be used (see "Using other back ends" below), but for convenience, Linux
binaries of the following are included in `resources/` and used by default: the SAT solver
MiniSat, the first-order termination prover NaTT, and the SMT solver Z3, which NaTT uses. These
binaries need a few common system libraries, which a minimal system may not have. On Ubuntu or
Debian:

    sudo apt install zlib1g libgomp1 libstdc++6

Optional: `xsltproc`, which is only needed to read *first-order* systems in XML format.

    sudo apt install xsltproc

Optional: Java 25 or newer, which is only needed to use AProVE as the first-order termination
prover instead of NaTT (see "Using other back ends" below).

    sudo apt install openjdk-25-jre-headless

### Building

In the main directory of WANDA, run:

    make

This creates a directory `bin/` with:

  * `wanda.exe`, the termination tool;
  * `converter.exe`, a tool to convert between input formats;
  * `resources/`, a copy of the programs that WANDA calls.

The included MiniSat and NaTT are Linux binaries. To build them from source instead, run
`make resources` (this needs `git`, `cmake` and `opam`; see the macOS section). After that, `make`
keeps using the self-built versions, until `make clean`.

To remove everything that was built, run `make clean`.

### Testing the installation

In the main directory of WANDA, run:

    ./WANDA benchmarks/afs/Mixed_HO_10_map.afs

The output should start with `YES`, followed by a termination proof:

    YES
    We consider the system Mixed_HO_10_map.

      Alphabet:

        cons : [a * list] --> list
        map : [list * a -> a] --> list
        nil : [] --> list
    ...

If the answer is `MAYBE` instead, WANDA probably cannot run the SAT solver. Check that
`resources/satsolver` starts.

To check the first-order prover, run this, which should also give `YES`:

    ./WANDA --verbose --disable=rr benchmarks/afs/Mixed_HO_10_if.afs

The output should contain the sentence "According to the external first-order termination prover,
this system is indeed terminating".

## Running WANDA

There are two ways to run WANDA:

  * **With the launcher `WANDA`.** This works from any directory. You can add the main directory
    of WANDA to your `PATH`, and then simply use `WANDA myfile.afs`. The launcher uses the option
    `--global`, so temporary files are written to the current directory, and first-order systems
    in XML format are not supported.

  * **By calling `wanda.exe` directly.** In this case, you must be in the `bin/` directory, since
    WANDA looks for the directory `resources/` in the place where it is started:

        cd bin
        ./wanda.exe ../benchmarks/afs/Mixed_HO_10_map.afs

Do not run WANDA several times in parallel from the same directory: the runs would overwrite each
other's temporary files.

The arguments and input formats are described in `README.txt`.

## Using other back ends

WANDA calls its back ends through the following files in `resources/`. Each of them can be
replaced by another program or script with the same behaviour. Both the launcher and
`wanda.exe` use the copy in `bin/resources/` that `make` creates, so run `make` again after
replacing a file.

  * `satsolver <input> <output>`: reads a formula in the DIMACS format from the input file, and
    writes `SAT` followed by a satisfying assignment, or `UNSAT`, to the output file.

  * `firstorderprover <file> <timeout>`: reads a first-order term rewriting system in the
    old human-readable format of the Termination Competition. It prints `YES`, `NO` or `MAYBE`
    on the first line, followed by an explanation.

    By default this calls NaTT. Newer versions of NaTT (2.x) do not read this format, so the
    included version should not simply be replaced by a newer one.

  * `firstordernonprover <file> <timeout>`: the same, but used for non-termination. After `NO`, the
    second line should give a non-terminating term. No such prover is included, so by default
    this file does nothing. With a suitable prover, WANDA can answer `NO` more often.

You can also choose a prover in `resources/` with the options `--firstorder` and
`--firstordernon`.

A second first-order termination prover is included: AProVE, in `resources/aprove-1.4.0/`. To
use it instead of NaTT, add `--firstorder=aprove` (or `-i aprove`):

    ./WANDA -i aprove benchmarks/afs/Mixed_HO_10_map.afs

AProVE needs Java 25 or newer, which can be installed on Ubuntu or Debian with:

    sudo apt install openjdk-25-jre-headless

Nothing else has to be installed. Without Java, the prover answers `MAYBE`, and with
`--verbose` WANDA shows why. AProVE uses WANDA's SAT solver, and also the SMT solvers `yices`
(version 1) and `z3` if they are installed, but it does not need them. The script
`resources/aprove` gives AProVE 10 seconds per call: this is to push AProVE towards faster
strategies, to allow Wanda enough time to complete the higher-order part of the proof afterwards.

## Running experiments

The program `support/evaluator.cpp` runs WANDA with several settings on a set of benchmarks, and
summarises the results in an HTML page. It is not built by default; build it with:

    make evaluator

This creates `bin/evaluator.exe`. Run it from the main directory of WANDA, with as arguments the
files and directories to test (directories are searched recursively; note that *every* file in them
is used, including files that WANDA does not support):

    ./bin/evaluator.exe benchmarks/afs benchmarks/afsm

The settings to compare are read from a configuration file; by default this is
`support/evaluator.in`. Running `./bin/evaluator.exe` without arguments explains its format.

The results are written to `evaluation/page.html`, with the full output of each run in
`evaluation/details/`. The `details/` directory is emptied at the start of each run, so it only
ever contains the results of the latest experiment. To protect other files, the evaluator refuses
to empty a `details/` directory that it did not create itself.

The following options can be given:

  * `--timeout=<seconds>`: the time limit for each run of WANDA (default: 60);
  * `--config=<file>`: the configuration file (default: `support/evaluator.in`);
  * `--output=<directory>`: where to place the results (default: `evaluation/`);
  * `--bin=<directory>`: the directory that contains `wanda.exe` (default: `bin/`).

For example:

    ./bin/evaluator.exe benchmarks/afs --timeout=5 --output=test/ --config=test.in

The evaluator runs WANDA from the `bin/` directory, one test at a time, using the `timeout`
command. File and directory names should not contain spaces. A run that crashes is counted as a
timeout.

## macOS

On macOS, `make` also builds MiniSat and NaTT (as `make resources` does), since the included
binaries are for Linux. In addition to a C++ compiler and `make`, you need:

  * `git` and `cmake`, to download and build MiniSat;
  * `opam` (the OCaml package manager), to build NaTT;
  * `z3`, which NaTT uses. NaTT finds the bundled Linux version `resources/natt/z3` first, so
    replace that file by a macOS version, or delete it and install `z3` (for example with
    Homebrew). Do this before running `make`, or run `make clean` and then `make` afterwards;
  * a `timeout` command. WANDA calls it by that name, so with GNU coreutils from Homebrew, which
    installs it as `gtimeout`, add coreutils' `gnubin` directory to your `PATH`:

        export PATH="$(brew --prefix)/opt/coreutils/libexec/gnubin:$PATH"

  * optionally Java 25 or newer, for AProVE. Homebrew's `openjdk` does not put `java` in your
    `PATH` by itself, so add it:

        export PATH="$(brew --prefix)/opt/openjdk/bin:$PATH"

The programs that were built are placed in `bin/resources/`. Both ways of running WANDA use them:
`wanda.exe` from `bin/`, and the launcher `./WANDA`, which looks in `bin/resources/` before
`resources/`. WANDA has not been tested on macOS yet.

## Docker

The directory `docker/` contains a Docker set-up that builds WANDA and NaTT from source, and also
contains AProVE with Java. In the main directory of WANDA, run:

    docker build -t wanda --build-context src=. docker
    docker run --rm -v "$PWD/benchmarks":/work:ro wanda afs/Mixed_HO_10_map.afs

See `docker/README.md` for how to use it on your own files, and on the benchmarks of the
Termination Problem Database.

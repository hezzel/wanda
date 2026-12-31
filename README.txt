Wanda is a command-line termination tool.  Given a file describing a
(higher-order) term rewriting system, she will return YES (the system
is terminating), NO (the system is non-terminating) or MAYBE
(termination status could not be determined).

---------------------------------------------------------------------
INSTALLATION AND SETUP:
=======================
You can build Wanda herself on linux and mac by typing `make` in
Wanda's root directory (you do need to have g++ installed).  This
will create bin/wanda.exe, which is the main executable.  You can
then run Wanda either by navigating into the bin/ directory and
calling `./wanda.exe` from there, or by calling `./WANDA` directly
from the root.  The runtime arguments are explained in the section
USAGE below.

Back-ends:
==========
To function properly, Wanda needs a SAT solver, and if possible, a
first-order termination prover.  These should be stored in the
resources/ directory.  The satsolver should be an executable file
called satsolver, which accepts DIMACS format, outputs either SAT
followed by an assignment, UNSAT, or anything else for a MAYBE,
and is invoked as:
  > ./satsolver <inputfile> <outputfile>
(It can of course also be a shell script which invokes some installed
solver.)
The first-order termination tool is expected to accept the
competition's old human-readable (not ARI) format.  This should be an
executable file called firstorderprover, which is invoked as:
  > ./firstorderprover <inputfile> <timeout in seconds>
You can also run Wanda without a first-order tool, by invoking her
with parameter -i none.

To simplify installation, pre-compiled linux binaries of open-source
tools (minisat for the sat-solver, and either NaTT or AProVE for the
first-order termination tool) are included in the resources/
directory.  In case these binaries do not work on your setup, you can
also use `make resources` to compile them from scratch.  (Note: `make
resources` only builds the backends; you still need to run `make` to
compile Wanda herself.)

Dependencies:
=============
Wanda itself needs only make and g++ to compile, and timeout to
run.

Compiling the resources requires git, cmake and opam, as well as zlib
headers (e.g., zlib1g-dev).

Running the included binaries (and the ones obtained from `make
resources`) requires libz, libstdc++, libgomp.  If AProVE is used as
a back-end instead of the default NaTT, Java 25 is required
(openjdk-25-jre-headless).

To be able to read first-order systems in XML format, xsltproc
should also be installed on the system.

Mac OS:
=======
On Mac, `make resources` is automatically done as part of `make`.
Moreover, you should also replace the bundled z3 file by a
compatible version of z3, or have z3 installed on your system
and remove the bundled resources/natt/z3 (run `make clean` before
`make` after doing this).  You also need to make sure some version of
timeout is available in the path.  Since this situation is a bit
more complex, it is advised to look at the more detailed information
in INSTALL.md.

More information:
=================
More detailed installation instructions are available in INSTALL.md.

---------------------------------------------------------------------
USING DOCKER:
=============

You can also run Wanda via docker.  The directory docker/ contains
a set-up for this, which builds not only Wanda but also NaTT from
source (and installs minisat and z3).

To build the docker image, run the following in the repository root
(assuming you have docker installed):

  > docker build -t wanda --build-context src=. docker

(Depending on your settings, you may need sudo.)

To run it on a file you have locally, try for instance:

  > docker run --rm -v "$PWD":/work:ro wanda benchmarks/afs/Mixed_HO_10_map.afs

Or, if you want to use AProVE instead of NaTT as the first-order
solver, and want verbose output and no use of the subterm criterion:

  > docker run --rm -v "$PWD/benchmarks":/work:ro wanda --verbose -i aprove -d subcrit afs/Mixed_HO_10_if.afs

(Note that AProVE can be used because it is included in the
installation; the docker setup does not allow non-included backend
tools to be used.)

See docker/README.d` for more information on how to use the docker
image for testing.
 
---------------------------------------------------------------------
USAGE:
======

The theory used in Wanda can be found at:
  * https://drops.dagstuhl.de/opus/frontdoor.php?source_opus=12358
    (A tool paper describing Wanda)
  * https://www.cs.ru.nl/~cynthiakop/phdthesis.pdf
    (Cynthia Kop's PhD thesis)

Command-line arguments:
  * <filename>
    If no file name is given, the user is prompted to type in a
    system in AFSM format.
    If several files are given, termination is proved for all of
    them.
  * <time>
    By default, a purely numeric input to WANDA is assumed to be the
    timeout; this number is completely ignored (for the moment).
  * --verbose, -v
    Give additional comments during execution, such as describing
    what the tool is doing.  When verbose is enabled, the proof
    output is printed during executing, rather than afterwards.
  * --silent, -s
    By default WANDA prints YES/NO/MAYBE followed by an explanation
    (a proof, counter example or the reason why deciding was
    difficult).  You can suppress this by choosing silent mode.
  * --formal, -l
    This forces Wanda to limit interest to techniques that have been
    formalised, and prints the output in a formal way.
  * --rewrite, -r
    Rather than proving termination, the user is prompted to type in
    a term, and this term is rewritten following the rules.
  * --format=<format>, -f <format>
    Rather than choosing the standard formalism associated with a
    file's extension, consider all input files in the given
    formalism.  Choices are the extensions listed below.
  * --firstorder=<file>, -i <file>
    WANDA uses a first-order termination prover, located in the
    resources/ directory, to prove termination of the first order
    part of the rules.  With this argument you can indicate which
    file in the resources/ directory should be used.  If none is
    indicated, WANDA will not attempt to use a first-order prover.
    If this is omitted, the file "firstorderprover" will be used.
    By default, this file is a version of NaTT. If you do not wish
    to use a first-order prover, just use -i none.
  * --firstordernon=<file>, -n <file>
    Similar as --firstorder=<file>, but considering a separate prover
    that is used for non-termination analysis.  This prover should,
    if possible, print a non-terminating term (in traditional
    first-order human-readable format) after printing NO.
  * --global, -g
    If this parameter is given, then the first-order termination
    prover and SAT solver are not expected to be in the resources
    directory, but rather available from the path.  This will also
    cause temporary files to be written in the current directory
    rather than a dedicated resource directory. First-order files in
    xml format are not supported when this option is used.
  * --disable=<list>, -d <list>
    You can disable certain features of WANDA; for example to
    disable non-termination proving and rules removal, use
    --disable=nt,rr or -d nt,rr (note that there is no space after
    the comma!).  The things you can disable are:
    - nt: non-termination proving
    - rr: direct use of reduction pairs and reduction pairs inside
      rule removal
    - rem: rule removal (ordering all rules at the same time is still
      possible)
    - dp: the dependency pair framework
    - static: the static dependency pair framework
    - dynamic: the dynamic dependency pair framework
    - sc: the subterm criterion (in the dependeny pair framework)
    - fr: formative rules
    - ur: usable rules
    - fwrt: formative rules with respect to an argument filtering
        (an experimental feature only for first-order systems)
    - uwrt: usable rules with respect to an argument filtering
        (an experimental feature only for first-order systems)
    - local: using tags and suchlike improvements for locality
    - graph: use the dependency graph
    - poly: polynomial interpretations
    - pprod: polynomial interpretations with products
    - horpo: recursive path ordering
  * --query=<property>, -q <property>
    Query whether the system has the given property; outputs YES or
    NO and does nothing else.  The property must be one of the
    following:
    - etalong
    - baseoutputs
    - local
    - pfp
    - strongpfp
    - leftlinear
    - fullyextended
    - algebraic (no meta-variables occur below an abstraction)
    - argumentfree (meta-variables do not take arguments)
  * --show, -w
    Just show the system (possibly converting it to an AFSM first)
    and abort.
  * --debug, -D
    Give additional debug information during execution.  More verbose
    than verbose, this is really just for debugging problems (for
    example, the entire formula table of HORPO is printed).
  * --style=<style>, -y <style>
    Creates output of the given style for the proof; default is plain.
    Possible styles are:
    - plain: just ascii
    - ansi: just ascii, but with ansi-colour characters
    - utf: prints to the terminal using utf8-characters
    - ansiutf: prints to the terminal using utf8-characters and
      ansi-colour
    - html: creates a page with codes (though not a proper html page
      at this time)
  * --output=<filename>, -o <filename>
    Prints only the YES/NO/MAYBE to stdout, and the rest to the given
    file.

Although multiple input formalisms are supported, they are all
converted to AFSMs, which is WANDA's underlying formalism.

The following extensions are currently supported:
  * file.afsm     -- an input file in graphical AFSM format
  * file.ari      -- an input file in the termination competition's
                     higher-order format; this is viewed as an AFSM
  * file.atrs     -- an input file in untyped applicative format
                     (human-readable); this is automatically assigned a
                     monomorphic typing
  * file.afs      -- an input file in Jouannaud's AFS format, using
                     simple types (this is a human-readable variation of
                     the competition's old XML format)
  * file.xml      -- the competition's old XML format, encoding an AFS

Example input files of all the supported formalisms are in the
benchmarks/ folder.

Note: the AFSM input format requires all identifiers to be built
exclusively from alphanumberic characters (and potentially the special
character '!').

---------------------------------------------------------------------
EVALUATOR:
==========
A side utility, provided for convenience, is the evaluator: this is a
simple script that runs Wanda on a number of files, with various
settings.  An example configuration file is provided in the `support`
directory.  You can generate the evaluator executable through
`make evaluator`, and then execute it through `./bin/evaluator.exe
<parameters>`. Invoking the evaluator without any parameters prints a
help text that explains the usage.

---------------------------------------------------------------------
CONVERTER:
==========
Another side utility is the converter: this is a tool for converting
between some of the formalisms above, using the existing code in
Wanda.  Mostly, this allows one to translate the other formalisms to
Wanda's AFSM format.

Just run `./bin/converter.exe` without further arguments for an
overview of the syntax.


# WANDA in Docker

*Most of this file was written by Claude Code (Anthropic's AI coding assistant).*

The image builds WANDA and its first-order back end (NaTT 1.9) from source, on Ubuntu 24.04.
MiniSat, Z3, xsltproc and Java come from Ubuntu's packages. The only prebuilt program is
AProVE (`aprove.jar` from WANDA's `resources/`), the alternative first-order back end.

## Build

Run this from the main directory of WANDA (the one that contains `docker/`):

    docker build -t wanda --build-context src=. docker

This needs BuildKit, the default builder since Docker 23 (on Ubuntu: package `docker-buildx`).

## Use

The image contains no benchmarks: you mount the directory with your files at `/work`. For
example, to analyse `mysystem.afs` in the current directory:

    docker run --rm -v "$PWD":/work wanda mysystem.afs

To try it on an example from WANDA's source tree, run this from the top of that tree:

    docker run --rm -v "$PWD/benchmarks":/work:ro wanda afs/Mixed_HO_10_map.afs

The answer should be YES.

The first line of output is YES (terminating), NO (non-terminating) or MAYBE, and the rest is
the proof. WANDA's options go after the image name; they are described in WANDA's `README.txt`.
For example, to use AProVE instead of NaTT as first-order termination prover:

    docker run --rm -v "$PWD/benchmarks":/work:ro wanda -i aprove afs/Mixed_HO_10_map.afs

Open a shell in the image, where `wanda` and `wanda-converter` are available:

    docker run --rm -it --entrypoint bash wanda

## Running the Termination Problem Database

The current higher-order benchmarks of the Termination Competition are in the TPDB-ARI
repository. To run WANDA on all of them, with a time limit of 60 seconds each:

    git clone --depth 1 https://github.com/TermCOMP/TPDB-ARI.git
    docker run --rm -v "$PWD/TPDB-ARI/Higher_Order_Rewriting":/work:ro --entrypoint bash wanda -c \
      'for f in */*.ari; do r=$(timeout 60 wanda "$f" | head -n 1); echo "$f ${r:-TIMEOUT}"; done' \
      > results.txt

Each line of `results.txt` gives a file and WANDA's answer: YES, NO, MAYBE, or TIMEOUT. To keep
the full proofs, write the whole output of each run to a file instead, in a directory that is
mounted without `:ro`.

The same works for any other directory of benchmarks: mount it at `/work` and adapt the pattern
`*/*.ari`.

## Limitations

- WANDA can use a second first-order prover that gives explicit counterexamples for
  non-termination. No freely distributable one is available, so the image has none. WANDA
  therefore answers MAYBE on some systems where it could otherwise answer NO.
- NaTT must stay at version 1.9 for now: WANDA writes first-order systems in a text format that
  NaTT 2.x no longer reads.

## Files

| File | Purpose |
|---|---|
| `Dockerfile` | the image |
| `wanda` | launcher; gives each run its own temporary directory |
| `firstorderprover`, `satsolver` | connect WANDA to NaTT and MiniSat |

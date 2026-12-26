# syntax=docker/dockerfile:1
# Written by Claude Code (Anthropic's AI coding assistant).
#
# Builds WANDA and its first-order back end NaTT from source, and adds the
# alternative first-order back end AProVE.  See README.md.
#
# Two build contexts are used: this directory, and the WANDA source tree, which
# is passed as the named context "src".

# ---------------------------------------------------------------- build stage
FROM ubuntu:24.04 AS build

RUN apt-get update && apt-get install -y --no-install-recommends \
      g++ make ocaml-nox libocamlgraph-ocaml-dev

# WANDA itself
WORKDIR /build/wanda
COPY --from=src Makefile ./
COPY --from=src src ./src
COPY --from=src resources ./resources
RUN make

# NaTT 1.9.  Do not replace this by a newer version: WANDA writes first-order
# systems in the human-readable TPDB format, and NaTT 2.x only reads XML.
WORKDIR /build
RUN tar -xzf wanda/resources/NaTT.1.9.src.tar.gz && make -C NaTT NaTT.exe

# -------------------------------------------------------------- runtime stage
FROM ubuntu:24.04

# minisat: SAT solver; z3: used by NaTT; xsltproc: used for first-order XML input;
# Java: used by AProVE
RUN apt-get update && apt-get install -y --no-install-recommends \
      minisat z3 xsltproc openjdk-25-jre-headless \
 && rm -rf /var/lib/apt/lists/*

COPY --from=build /build/wanda/bin/wanda.exe     /opt/wanda/wanda.exe
COPY --from=build /build/wanda/bin/converter.exe /opt/wanda/converter.exe
COPY --from=build /build/NaTT/NaTT.exe           /opt/wanda/NaTT.exe
COPY --from=src resources/xtc2tpdb.xsl           /opt/wanda/xtc2tpdb.xsl
COPY --from=src resources/aprove                 /opt/wanda/aprove
COPY --from=src resources/aprove-1.4.0           /opt/wanda/aprove-1.4.0
COPY --from=src LICENSE NOTICE                   /opt/wanda/
COPY --from=src licences                         /opt/wanda/licences
COPY --chmod=755 firstorderprover satsolver      /opt/wanda/
COPY --chmod=755 wanda                           /usr/local/bin/
# The copied files keep their original permissions, so make them readable for
# users other than root.
RUN chmod -R a+rX /opt/wanda
# "solver" is the command name that the Termination Competition requires
RUN ln -s /opt/wanda/converter.exe /usr/local/bin/wanda-converter \
 && ln -s wanda /usr/local/bin/solver

# Files of the user are expected to be mounted here.
WORKDIR /work
ENTRYPOINT ["wanda"]

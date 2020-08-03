# Introduction

When you need nightly GHC or custom GHC on ubuntu/debian, please refer following steps.

# Build nightly GHC

Following steps makes a tarball of GHC on docker.
Then you get ghc-8.11.0-gc.tgz of nightly GHC.

```
# Build docker image
$ cat > Dockerfile
FROM nvidia/cuda:10.0-runtime-ubuntu18.04
ARG VERSION=1.5.0

RUN apt update -qq && \
    apt -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install locales software-properties-common apt-transport-https  wget unzip libtinfo-dev && \
    add-apt-repository -y ppa:hvr/ghc && \
    apt update -qq && \
    apt -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install build-essential zlib1g-dev liblapack-dev libblas-dev ghc-8.10.1 cabal-install-3.0 alex curl wget unzip git

ENV PATH /opt/ghc/bin:/root/.cabal/bin:$PATH
RUN cabal update && cabal v1-install happy

RUN git clone https://gitlab.haskell.org/ghc/ghc.git
WORKDIR ghc
RUN git checkout wip/perform-blocking-gc
RUN git submodule init && git submodule update

RUN apt -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install autoconf automake

# When you have custom patch, try it.
COPY gc.patch .
RUN patch -p1 < gc.patch

RUN ./boot
RUN ./configure --prefix=/opt/ghc/8.11.0-gc
RUN make -j8
RUN make install
RUN tar cvfz ghc-8.11.0-gc.tgz /opt/ghc/8.11.0-gc

$ docker built -t nightly-ghc .
$ docker run --rm -it nightly-ghc bash
root@5f0093cf9b70:/ghc#
# check container id (5f0093cf9b70)

##
$ docker cp 5f0093cf9b70:/ghc/ghc-8.11.0-gc.tgz .
```

# Install nightly GHC

To install above tarball, untar it on root-directory and make links of both nightly ghc and cabal.
```
$ cd / && tar xvfz /ghc/ghc-8.11.0-gc.tgz
$ cd /opt/ghc 
$ mv bin bin.org
$ ln -s 8.11.0-gc/bin .
$ cd 8.11.0-gc && ln -s /opt/ghc/bin.bak/cabal .
```


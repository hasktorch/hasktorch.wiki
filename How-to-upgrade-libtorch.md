# Introduction

hasktorch uses prebuilt libtorch of pytorch.org.
This document shows how to upgrade libtorch.

Here is the PR when upgrading from libtorch-1.7 to libtorch-1.8.
https://github.com/hasktorch/hasktorch/pull/531

# How to upgrade

## Step 1. Upload prebuild libtorch to hasktorch/libtorch-binary-for-ci

Take a snapshot of the pytorch.org binary files, and make packages for linux. upload the files to https://github.com/hasktorch/libtorch-binary-for-ci/releases.

The purpose is to prevent unexpected errors in CI.

The URL of the files is adhoc, so if you get an error, check pytorch.org.

### Setup

```
## Install gh command (https://cli.github.com/)
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key C99B11DEB97541F0
sudo apt-add-repository https://cli.github.com/packages
sudo apt update
sudo apt install gh

## Install alien and fakeroot to make deb/rpm files for linux.
sudo apt install alien fakeroot
```

### Download and Make Packages

```
git clone git@github.com:hasktorch/libtorch-binary-for-ci.git
cd libtorch-binary-for-ci
## Bump the version of libtorch in Makefile.
sed -i -e 's/1.8.0/1.8.1/g' Makefile
## Download prebuilt libtorch, and make some packages.
make
## Upload libtorch files to releases
make upload
## Commit and push
git commit -a
git push
```

## Step 2. Update hasktorch/libtorch-nix repository

## Step 3. Update hasktorch/homebrew-libtorch-prebuild repository

## Step 4. Update hasktorch/hasktorch repository

### Step 4-1. Update nix and deps/get-deps.sh

```
git clone git@github.com:hasktorch/hasktorch.git
cd hasktorch
niv update libtorch-nix
sed -i -e 's/1.8.0/1.8.1/g' deps/get-deps.sh
```

### Step 4-2. Update libtorch-ffi package with codegen

### Step 4-3. Update hasktorch package with codegen

### Step 4-4. Create a PR and Test it





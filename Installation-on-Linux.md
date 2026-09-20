# Installation on Linux

This page describes how to install STOAT and its dependencies on Linux.

## Dependencies

STOAT requires the following dependencies:

* `jansson`
* `Protobuf`
* `Boost`
* `htslib`
* `valgrind`

They can be installed on Debian/Ubuntu-based systems with:

```bash
sudo apt-get update
sudo apt-get install build-essential cmake pkg-config \
    libjansson-dev protobuf-compiler libprotoc-dev libprotobuf-dev \
    libboost-all-dev libhts-dev valgrind
```

### Optional dependencies

* [vg](https://github.com/vgteam/vg) — optional

STOAT uses [libbdsg](https://github.com/vgteam/libbdsg) and [libvgio](https://github.com/vgteam/libvgio), both of which depend on [libhandlegraph](https://github.com/vgteam/libhandlegraph).

STOAT uses its own copies of these libraries. However, if compatible libraries are already installed on your system, version conflicts may occur. In general, the latest versions of these tools should work.

## Docker

STOAT can also be built and run using Docker.

* [Dockerfile](https://github.com/Pa-Tou/stoat/blob/main/Dockerfile)
* Docker image on [Quay.io](https://quay.io/repository/patou/stoat?tab=tags): `quay.io/patou/stoat`

## Build

Clone the repository with its submodules:

```bash
git clone --recursive https://github.com/Pa-Tou/stoat.git
cd stoat
```

Create the build directory and compile STOAT:

```bash
cmake -S . -B build
cmake --build build --parallel
```

The `stoat` binary will be created in `stoat/bin`.

From the main STOAT directory, run:

```bash
./bin/stoat
```

> **Note:** STOAT currently uses dynamic compilation on Linux.
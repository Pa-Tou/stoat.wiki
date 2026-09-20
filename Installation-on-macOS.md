# Installation on macOS

This page describes how to install STOAT and its dependencies on macOS.

## Dependencies

STOAT requires several dependencies that can be installed using [Homebrew](https://brew.sh/).

### Homebrew dependencies

Install the required Homebrew packages:

```bash
brew install libomp htslib boost pkg-config
```

### Protobuf

STOAT requires Protobuf v29.0 Install it locally with:

```bash
cd ~/local

git clone --branch v29.0 https://github.com/protocolbuffers/protobuf.git
cd protobuf

git submodule update --init --recursive

cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_CXX_STANDARD=17 \
    -DCMAKE_CXX_STANDARD_REQUIRED=ON \
    -DCMAKE_CXX_EXTENSIONS=OFF \
    -Dprotobuf_BUILD_TESTS=OFF \
    -DCMAKE_INSTALL_PREFIX="$HOME/local/protobuf"

cmake --build build --parallel "$(sysctl -n hw.ncpu)"
cmake --install build
```

### Jansson

STOAT requires Jansson v2.14 Install it locally with:

```bash
cd ~/local

git clone --branch v2.14 https://github.com/akheron/jansson.git
cd jansson

cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX="$HOME/local/jansson" \
    -DJANSSON_BUILD_DOCS=OFF \
    -DJANSSON_BUILD_TESTS=OFF

cmake --build build --parallel "$(sysctl -n hw.ncpu)"
cmake --install build
```

### Environment variables

Add the locally installed libraries and Homebrew dependencies to the environment:

```bash
export PKG_CONFIG_PATH="$HOME/local/jansson/lib/pkgconfig:$(brew --prefix htslib)/lib/pkgconfig:$PKG_CONFIG_PATH"

export CMAKE_PREFIX_PATH="$HOME/local/protobuf:$HOME/local/jansson:$(brew --prefix htslib):$(brew --prefix boost):$CMAKE_PREFIX_PATH"
```

These variables must be set before configuring STOAT.

### Optional dependencies

* [vg](https://github.com/vgteam/vg) — optional

STOAT uses [libbdsg](https://github.com/vgteam/libbdsg) and [libvgio](https://github.com/vgteam/libvgio), both of which depend on [libhandlegraph](https://github.com/vgteam/libhandlegraph).

STOAT uses its own copies of these libraries. However, if compatible libraries are already installed on your system, version conflicts may occur. In general, the latest versions of these tools should work.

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

> **Note:** STOAT currently uses dynamic compilation on macOS.
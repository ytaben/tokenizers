# syntax=docker/dockerfile:1.3

FROM ghcr.io/plc-lang/rust-llvm:latest as builder-rust
ARG TARGETPLATFORM
WORKDIR /workspace

# Ensure LLVM toolchain is used for all C/C++ and archiving
ENV CC=clang \
    CXX=clang++ \
    AR=llvm-ar \
    RANLIB=llvm-ranlib \
    NM=llvm-nm

# Install libc++ headers and LLVM binutils (llvm-ar), plus lld and pkg-config
# Include static variants for libc++/libc++abi if available
RUN apt-get update && apt-get install -y --no-install-recommends \
    clang lld llvm libc++-dev libc++abi-dev pkg-config && \
    rm -rf /var/lib/apt/lists/*

# Provide cargo configuration that pins clang/lld and libc++
COPY ./.cargo ./.cargo

COPY ./benches ./benches
COPY ./src ./src
COPY ./Cargo.toml ./Cargo.toml
COPY ./Cargo.lock ./Cargo.lock
RUN cargo build --release

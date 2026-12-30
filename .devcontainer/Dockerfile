
# Using Debian based rust container.
FROM  mcr.microsoft.com/devcontainers/rust:latest

# Install packages to build elf2uf2-rs and USB communications.
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
        pkg-config \
        libudev-dev \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*

USER vscode

# Install Arm target tools and utility tools.
RUN rustup target add \
        thumbv6m-none-eabi \
        thumbv7m-none-eabi \
        thumbv7em-none-eabihf \
        thumbv8m.main-none-eabihf \
    && cargo install cargo-generate elf2uf2-rs \
    && rm -rf /home/vscode/.cargo/registry/cache/* \
    && rm -rf /home/vscode/.cargo/git/db/*

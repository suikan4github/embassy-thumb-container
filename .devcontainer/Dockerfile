
# Using Debian based rust container.
FROM  mcr.microsoft.com/devcontainers/rust:latest

# Install packages to build elf2uf2-rs and USB communications.
# picotool is for RP2350, which elf2uf2-rs does not support.
RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get upgrade -y \
    && apt-get -y install --no-install-recommends \
        pkg-config \
        libudev-dev \
        picotool \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*

USER vscode

# Install Arm target tools and utility tools.
RUN rustup target add \
        thumbv6m-none-eabi \
        thumbv7m-none-eabi \
        thumbv7em-none-eabihf \
        thumbv8m.main-none-eabihf \
    && cargo install cargo-generate elf2uf2-rs \
    && rm -rf "$CARGO_HOME/registry" "$CARGO_HOME/git"

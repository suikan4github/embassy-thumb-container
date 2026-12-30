
# ベースイメージとしてMicrosoftのDev Container用のDebianイメージを使用
FROM  mcr.microsoft.com/devcontainers/rust:latest

# elf2uf2-rsのビルド・USB通信に必要なシステムパッケージをインストール
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
        pkg-config \
        libudev-dev \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*

# vscodeユーザーに切り替えてARMターゲットとツールをインストール
USER vscode

# ARM Thumb ターゲットの追加とツールのインストール
RUN rustup target add \
        thumbv6m-none-eabi \
        thumbv7m-none-eabi \
        thumbv7em-none-eabihf \
        thumbv8m.main-none-eabihf \
    && cargo install cargo-generate elf2uf2-rs \
    && rm -rf /home/vscode/.cargo/registry/cache/* \
    && rm -rf /home/vscode/.cargo/git/db/*

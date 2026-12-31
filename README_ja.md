<div style="text-align: right;">
<a href="README.md">English</a>
</div>

# embassy-thumb-container
これは、embassy-rsのArm thumbターゲット向けのDevcontainerリポジトリです。

## 詳細
このdevcontainerは、Arm thumbアーキテクチャ向けのRust開発環境を提供します。

デフォルトでは、次のアーキテクチャをサポートします。

- thumbv6m-none-eabi（Cortex-M0、M0+）
- thumbv7m-none-eabi（Cortex-M3）
- thumbv7em-none-eabihf（Cortex-M4F、M7）
- thumbv8m.main-none-eabihf（Cortex-M33、M55、M85）
- ホストアーキテクチャに応じて、次のいずれかを使用
  - x86_64-unknown-linux-gnu
  - aarch64-unknown-linux-gnu

デフォルトで次のツールがインストールされています。
- cargo-generate
- elf2uf2-rs（RP2040のみ）
- picotool（RP2350用）

## 使用方法
`.devcontainer/devcontainer.json`ファイルからこのコンテナイメージを使用します。

### 最小構成
Arm thumbアーキテクチャ向けのembassyアプリケーションをビルドおよびテストするための簡単な構成です。

`.devcontainer/devcontainer.json`：
```json
{
  "name": "Embassy Thumb Dev",
  "image": "ghcr.io/suikan4github/embassy-thumb-container:latest"
}
```

### RP2040/RP2350へのイメージ書き込み
以下の構成を使うと、BOOTSELモードのボードにイメージを書き込めます。
コマンドはチップによって異なります。

RP2040：
```sh
elf2uf2-rs -d <ELFファイル>
```

RP2350（`elf2uf2-rs`は対応していません）：
```sh
picotool uf2 convert <ELFファイル> -t elf app.uf2
cp app.uf2 /run/media/*/RP2350/
```

### FedoraでのRP2040/RP2350 USBマスストレージ
この構成では、ホストの`/run/media`をマウントし、`elf2uf2-rs -d`コマンドでイメージを書き込むことができます。

`.devcontainer/devcontainer.json`：
```json
{
	"name": "Embassy Thumb Dev",
	"image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
	// ビルドしたイメージをRasPi Picoに書き込むため、USBマスストレージのホストマウントポイントをマウントします。
	"mounts": [
		"source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
	],
	// Fedoraで/run/mediaをマウントできるようにするため、セキュリティオプションを無効化します。
	"runArgs": [
		"--userns=keep-id",
		"--security-opt=label=disable"
	],
	// /run/mediaへのアクセスでPermission deniedを回避するため、ユーザーIDを調整します。
	"remoteUser": "vscode",
	"updateRemoteUserUID": false
}
```

### UbuntuでのRP2040/RP2350 USBマスストレージ
この構成では、ホストの`/run/media`をマウントし、`elf2uf2-rs -d`コマンドでイメージを書き込むことができます。

`.devcontainer/devcontainer.json`：
```json
{
	"name": "Embassy Thumb Dev",
	"image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
	// ビルドしたイメージをRasPi Picoに書き込むため、USBマスストレージのホストマウントポイントをマウントします。
	"mounts": [
		// Ubuntu 24.04
//		"source=/media,target=/media,type=bind,bind-propagation=rslave"
		// Ubuntu 26.04
		"source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
],
	// /run/mediaへのアクセスでPermission deniedを回避するため、ユーザーIDを調整します。
	"remoteUser": "vscode",
	"updateRemoteUserUID": false
}
```

### WSL2でのRP2040/RP2350 USBマスストレージ
この構成では、ホストの`/run/media`をマウントし、`elf2uf2-rs -d`コマンドでイメージを書き込むことができます。

USBマスストレージデバイスをWSL2で正しく認識させるには、特別な構成が必要です。Windowsホストで`usbipd`を使用してUSBデバイスをWSL2と共有し、コンテナ内でマウントポイントが正しく設定されていることを確認します。詳細は[WSL2_ja.md](WSL2_ja.md)を参照してください。

`.devcontainer/devcontainer.json`：
```json
{
	"name": "Embassy Thumb Dev",
	"image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
	// ビルドしたイメージをRasPi Picoに書き込むため、USBマスストレージのホストマウントポイントをマウントします。
	"mounts": [
		"source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
],
	// /run/mediaへのアクセスでPermission deniedを回避するため、ユーザーIDを調整します。
	"remoteUser": "vscode",
	"updateRemoteUserUID": false
}
```

## 複数ディストリビューションでの使用方法
複数のディストリビューションで同じ開発コンテナ構成を使用する必要がある場合は、ディストリビューションごとにサブディレクトリを作成した`.devcontainer`ディレクトリを用意できます。この場合、VS Codeは使用中のディストリビューションに応じて、適切なサブディレクトリの選択を求めます。

```
.devcontainer/
├── FEDORA-podman
│   └── devcontainer.json
├── UBUNTU-docker
│   └── devcontainer.json
└── WSL-docker copy
    └── devcontainer.json
```

## ライセンス
このプロジェクトは[MITライセンス](LICENSE)のもとで配布されています。

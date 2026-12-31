<div style="text-align: right;">
<a href="README_ja.md">日本語</a>
</div>

# embassy-thumb-container
This is a Devcontainer repository for the embassy-rs Arm thumb target. 

## Details
This devcontainer provides the Rust development environment for the
Arm thumb architecture.

The following architectures are supported by default : 

- thumbv6m-none-eabi ( Cortex-M0, M0+)
- thumbv7m-none-eabi (Cortex-M3)
- thumbv7em-none-eabihf (Cortex-M4F, M7)
- thumbv8m.main-none-eabihf ( Cortex-M33, M55, M85,)
- Up to host architecture, one of the following.
  - x86_64-unknown-linux-gnu
  - aarch64-unknown-linux-gnu

The following tools are installed by default:
- cargo-generate
- elf2uf2-rs (RP2040 only)
- picotool (for RP2350)

## Usage 
Use this container image from the `.devcontainer/devcontainer.json` file.
### Minimum configuration
Simple configuration to build and test the embassy application for
Arm thumb architecture.

`.devcontainer/devcontainer.json` :
```json
{
  "name": "Embassy Thumb Dev",
  "image": "ghcr.io/suikan4github/embassy-thumb-container:latest"
}
```

### Writing the image to RP2040/RP2350
The configurations below let you write the image to a board in BOOTSEL mode.
The command depends on the chip.

RP2040:
```sh
elf2uf2-rs -d <ELF file>
```

RP2350 (`elf2uf2-rs` does not support it):
```sh
picotool uf2 convert <ELF file> -t elf app.uf2
cp app.uf2 /run/media/*/RP2350/
```

### RP2040/RP2350 USB mass storage on Fedora
This configuration allows to mount the `/run/media` of the host
and allows to write image by `elf2uf2-rs -d` command.

`.devcontainer/devcontainer.json` :
```json
{
	"name": "Embassy Thumb Dev",
	"image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
	// Mount the USB mass storage host mount point to write the build image to RasPi Pico.
	"mounts": [
		"source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
	],
	// To allow mounting /run/media on Fedora, we need to disable the security option.
	"runArgs": [
		"--userns=keep-id",
		"--security-opt=label=disable"
	],
	// To refuse the permission denied on acccess to /run/media, 
	// we need to tweak the userID.
	"remoteUser": "vscode",
	"updateRemoteUserUID": false
}
```

### RP2040/RP2350 USB mass storage on Ubuntu
This configuration allows to mount the `/run/media` of the host
and allows to write image by `elf2uf2-rs -d` command.

`.devcontainer/devcontainer.json` :
```json
{
	"name": "Embassy Thumb Dev",
	"image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
	// Mount the USB mass storage host mount point to write the build image to RasPi Pico.
	"mounts": [
		// Ubuntu 24.04
//		"source=/media,target=/media,type=bind,bind-propagation=rslave"
		// Ubuntu 26.04 
		"source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
],
	// To refuse the permission denied on acccess to /run/media, 
	// we need to tweak the userID.
	"remoteUser": "vscode",
	"updateRemoteUserUID": false
}
```
### RP2040/RP2350 USB mass storage on WSL2
This configuration allows to mount the `/run/media` of the host
and allows to write image by `elf2uf2-rs -d` command.

You need a special configuration for WSL2 to properly recognize USB mass storage devices. This involves using `usbipd` on the Windows host to share the USB device with WSL2 and ensuring the mount point is correctly set up within the container. See [WSL2.md](WSL2.md) for detailed instructions.

`.devcontainer/devcontainer.json` :
```json
{
	"name": "Embassy Thumb Dev",
	"image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
	// Mount the USB mass storage host mount point to write the build image to RasPi Pico.
	"mounts": [
		"source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
],
	// To refuse the permission denied on acccess to /run/media, 
	// we need to tweak the userID.
	"remoteUser": "vscode",
	"updateRemoteUserUID": false
}
```

## How to use on the multiple distributions
In the case you need to use the same development container configuration across multiple distributions, you can create a `.devcontainer` directory with the multiple subdirectories for each distribution. In this case, VS Code will ask you to select the appropriate subdirectory based on the distribution you are using.

```
.devcontainer/
├── FEDORA-podman
│   └── devcontainer.json
├── UBUNTU-docker
│   └── devcontainer.json
└── WSL-docker copy
    └── devcontainer.json
```

## License
This project is distributed under the [MIT license](LICENSE) .
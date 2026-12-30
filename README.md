# embassy-thumb-container
Container repository for the embassy-rs Arm thumb target. 

## Details
This container provides the Rust development environment for the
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
- elf2uf2-rs

## Usage 
Use the image from the `.devcontainer/devcontainer.json` file.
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

### RP2040/RP2350 USB mass storage on Fedora
This configuration allows to mount the `/run/media` of the host
and allows to write image by `elf2uf2-rs -d` command.

`.devcontainer/devcontainer.json` :
```json
{
  "name": "Embassy Thumb Dev",
  "image": "ghcr.io/suikan4github/embassy-thumb-container:latest",
  "remoteUser": "vscode",
  "updateRemoteUserUID": false,
  "runArgs": [
    "--userns=keep-id",
    "--security-opt=label=disable"
  ],
  "mounts": [
    "source=/run/media,target=/run/media,type=bind,bind-propagation=rslave"
  ]
}
```

## License
This project is distributed under the [MIT license](LICENSE) .
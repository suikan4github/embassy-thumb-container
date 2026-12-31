# WSL 2 (Windows 11) Ubuntu 環境での設定
WSL2環境でRaspberry Pi PicoのBOOTSELモードを使うための設定方法を説明します。

## 前提条件
- Windows 11 がインストールされていること
- WSL 2 が有効になっていること
- Ubuntu が WSL 2 上で動作していること

## 問題
WSL2環境では、USBデバイスが直接認識されないため、Raspberry Pi PicoをBOOTSELモードで接続してもWSLからは見えません。これにより、Picoへの書き込みやデバッグができません。マウントを手作業で行うこともできますが、毎回の手順が煩雑になります。

そこでusbipdを使用して、USBデバイスをWSLから認識させます。usbipdはWindows側でUSBデバイスを共有し、WSL側からアクセスできるようにするツールです。

## Windowsへのusbipdのインストールと設定

まず、usbipdをインストールします。

```sh
winget install --interactive --exact dorssel.usbipd-win
```

次にPowerShellを管理者権限で開き、Raspberry Pi PicoをBOOTSELモードで接続した状態で、以下のコマンドを実行します。

```powershell
usbipd list
```

これにより、接続されているUSBデバイスの一覧が表示されます。Raspberry Pi Picoが表示されていることを確認します。

表示されたら、以下のコマンドでPicoをWSLに接続します。

```powershell
usbipd bind -b <BusID>
usbipd attach --wsl --hardware-id 2e8a:0003 --auto-attach
```

`<BusID>`には、先ほどの一覧で確認したPicoのバスIDを指定します。
ハードウェアID `2e8a:0003`はRP2040のものです。RP2350の場合は`2e8a:000f`を指定してください。

これでBOOTSELモードのPicoをUSBポートに挿すと、PicoがWSLから認識されるようになります。
## WSL側での設定

まず、マウント先のディレクトリを作成します。
```sh
sudo mkdir -p /run/media/${USER}/RPI-RP2 /run/media/${USER}/RP2350
sudo chown -R ${USER}:${USER} /run/media/${USER}/
```

次にudevルールを作成して、Picoが接続されたときに自動的にマウントされるようにします。
なお、このコードはファイルへの書き込み時に`${USER}`や`id -u`、`id -g`が展開されるようにしているため、シングルクォートではなくダブルクォートを使用します。

スクリプト内で実行すると正常に動作しないため、必ずシェル上で直接実行してください。
```sh
sudo tee /etc/udev/rules.d/99-rpi-rp2-automount.rules << EOF
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RPI-RP2", RUN+="/usr/bin/systemd-mount --no-block --automount=no -o uid=$(id -u),gid=$(id -g),flush /dev/%k /run/media/${USER}/RPI-RP2"
ACTION=="remove", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RPI-RP2", RUN+="/usr/bin/systemd-mount --umount /run/media/${USER}/RPI-RP2"
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RP2350", RUN+="/usr/bin/systemd-mount --no-block --automount=no -o uid=$(id -u),gid=$(id -g),flush /dev/%k /run/media/${USER}/RP2350"
ACTION=="remove", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RP2350", RUN+="/usr/bin/systemd-mount --umount /run/media/${USER}/RP2350"
EOF
sudo udevadm control --reload-rules
```

これで、Raspberry Pi PicoをBOOTSELモードで接続すると、自動的に`/run/media/${USER}/RPI-RP2`（RP2040）または`/run/media/${USER}/RP2350`（RP2350）にマウントされます。

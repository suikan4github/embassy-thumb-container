# WSL 2 (Windows 11) Ubuntu 環境での設定
WSL2環境でRaspbery Pi PicoのBOOTSELモードを使うための設定方法を説明する。

## 前提条件
- Windows 11 がインストールされていること
- WSL 2 が有効になっていること
- Ubuntu が WSL 2 上で動作していること

## 問題
WSL2環境では、USBデバイスが直接認識されないため、Raspberry Pi PicoをBOOTSELモードで接続してもWSLからは見えない。これにより、Picoへの書き込みやデバッグができない。マウントを手作業で行うこともできるが、毎回の手順が煩雑になる。

そこでusbipdを使用して、USBデバイスをWSLから認識させる方法を取る。usbipdはWindows側でUSBデバイスを共有し、WSL側からアクセスできるようにするツールである。

## Windowsへのusbipdのインストールと設定

まず、usbipdをインストールする。

```sh
winget install --interactive --exact dorssel.usbipd-win
```

次にPowerShellを管理者権限で開き、Raspberry Pi PicoをBOOTSELモードで接続した状態で、以下のコマンドを実行する。

```powershell
usbipd list
```

これにより、接続されているUSBデバイスの一覧が表示される。Raspberry Pi Picoが表示されていることを確認する。

表示されたら、以下のコマンドでPicoをWSLに接続する。

```powershell
usbipd bind -b <BusID>
usbipd attach --wsl --hardware-id 2e8a:0003 --auto-attach
```

`<BusID>`には、先ほどの一覧で確認したPicoのバスIDを指定する。

これでBOOTSELモードのPicoをUSBポートに挿すと、PicoがWSLから認識されるようになる。
## WSL側での設定

まず、マウント先のディレクトリを作成する。
```sh
sudo mkdir -p /run/media/${USER}/RPI-RP2
sudo chown -R ${USER}:${USER} /run/media/${USER}/
```

次にudevルールを作成して、Picoが接続されたときに自動的にマウントされるようにする。
なお、このコードはファイルへの書き込み時に`${USER}`や`id -u`、`id -g`が展開されるようにしているため、シングルクォートではなくダブルクォートを使用している。

スクリプト内で実行すると正常に動作しないため、必ずシェル上で直接実行すること。
```sh
sudo tee /etc/udev/rules.d/99-rpi-rp2-automount.rules << EOF
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RPI-RP2", RUN+="/usr/bin/systemd-mount --no-block --automount=no -o uid=$(id -u),gid=$(id -g),flush /dev/%k /run/media/${USER}/RPI-RP2"
ACTION=="remove", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RPI-RP2", RUN+="/usr/bin/systemd-mount --umount /run/media/${USER}/RPI-RP2"
EOF
sudo udevadm control --reload-rules
```

これで、Raspberry Pi PicoをBOOTSELモードで接続すると、自動的に`/run/media/${USER}/RPI-RP2`にマウントされるようになる。

# kingston-fury-rgb-off

Turn off the RGB LEDs of Kingston FURY DDR5 modules on Linux with a small Bash script that talks only to the LED controllers. No OpenRGB, no `spd5118` unloading.

[Português](README.pt-BR.md) · [Evidence](docs/evidence.md)

> **Use at your own risk.** The protocol is community reverse-engineered, not documented by Kingston. Writing to the wrong device over SMBus can damage hardware, including memory.

## Tested on one machine only

| Item | Value |
|---|---|
| Board | ASRock B650M PG Riptide (AMD), BIOS 3.01 |
| Memory | 2 x 8 GB, SPD part number `KF560C36-8` |
| Kernel | 7.2.15-4-omarchy (Arch Linux) |
| SPD / LED addresses | `0x51`, `0x53` / `0x61`, `0x63` |

Manual `off` works, and the service ran successfully on the one system boot tested. **Suspend/resume has not been tested.**

## Limitations

- The module does not keep the setting: LEDs are lit from power-on until the service runs.
- Adapter name, LED addresses, SPD addresses and module count (`0x27 0x02`) are **hard-coded for the machine above**. Do not run it elsewhere without adapting them.
- If only the final "end transfer" write fails, the script still exits successfully.

## How it works

1. Finds the SMBus adapter by name, not by bus number.
2. Refuses any address outside the allow-list.
3. Refuses to continue if the expected DIMMs are not present.
4. Reads the `FURY` signature on every target before changing any setting.
5. Sets static mode, black, brightness 0, and closes the transaction even on failure.

## Before you start

Requires `i2c-tools`. Back up the SPD of each module and keep a copy off the machine (adjust bus and addresses):

```bash
mkdir -p ~/ram-spd-backup
for a in 6-0051 6-0053; do cat /sys/bus/i2c/devices/$a/eeprom > ~/ram-spd-backup/spd-$a.bin; done
sha256sum ~/ram-spd-backup/spd-*.bin
```

SPD dumps may contain module serial numbers. Do not publish them.

## Usage

```bash
./bin/ram-rgb-off dry-run          # print the commands, no hardware writes
sudo ./bin/ram-rgb-off check       # verify the signature (opens and closes a transaction)
sudo ./bin/ram-rgb-off off 0x61    # one module first
sudo ./bin/ram-rgb-off off 0x63
```

## Install

```bash
sudo install -m 755 bin/ram-rgb-off /usr/local/bin/ram-rgb-off
sudo install -m 644 systemd/ram-rgb-off.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now ram-rgb-off.service
```

## Uninstall

```bash
sudo systemctl disable ram-rgb-off.service
sudo rm /usr/local/bin/ram-rgb-off /etc/systemd/system/ram-rgb-off.service
```

If the memory sensors disappear or the LEDs behave oddly, disable the service, shut down and cut power for 30 seconds.

## Credits and license

- Write sequence based on [Atoms/fury-rgb](https://github.com/Atoms/fury-rgb) (MIT).
- Signature check based on the Kingston FURY controller in [OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB) (GPL-2.0-or-later).

Licensed under GPL-2.0-or-later. Not affiliated with Kingston or ASRock.

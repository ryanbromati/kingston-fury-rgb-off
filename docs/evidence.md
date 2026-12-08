# Evidence

Collected on 2026-12-08 on the machine described in the README. Hostname removed from logs.

## LED controllers present (read-only probe)

```
$ sudo i2cdetect -y -r 6 0x61 0x63
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
60:    61 -- 63
```

## Signature check

```
$ sudo ./ram-rgb-off check
FURY controller found at 0x61 (bus 6)
FURY controller found at 0x63 (bus 6)
```

## Visual result

Modules were turned off one at a time. The owner confirmed that the first went dark while the second stayed lit, then that both were dark. No photos were taken.

## Service run

```
2026-12-08T14:50:42-03:00 systemd[1]: Starting Turn off RAM RGB LEDs...
2026-12-08T14:50:45-03:00 ram-rgb-off[43394]: FURY controller found at 0x61 (bus 6)
2026-12-08T14:50:45-03:00 ram-rgb-off[43394]: FURY controller found at 0x63 (bus 6)
2026-12-08T14:50:46-03:00 systemd[1]: ram-rgb-off.service: Deactivated successfully.
2026-12-08T14:50:46-03:00 systemd[1]: Finished Turn off RAM RGB LEDs.
```

## Service run at boot

Automatic run on the first system boot after installation. The owner confirmed that both modules went dark on their own.

```
2026-12-08T14:56:21-03:00 systemd[1]: Starting Turn off RAM RGB LEDs...
2026-12-08T14:56:24-03:00 ram-rgb-off[2354]: FURY controller found at 0x61 (bus 6)
2026-12-08T14:56:24-03:00 ram-rgb-off[2354]: FURY controller found at 0x63 (bus 6)
2026-12-08T14:56:24-03:00 systemd[1]: ram-rgb-off.service: Deactivated successfully.
2026-12-08T14:56:24-03:00 systemd[1]: Finished Turn off RAM RGB LEDs.
```

After that boot: no kernel warnings from i2c/SMBus/`spd5118`, both sensors present, 15 GiB of memory visible, both SPD EEPROMs identical to the backup.

## Memory health after the writes

```
spd5118-i2c-6-51
Adapter: SMBus PIIX4 adapter port 0 at 0b00
temp1:        +38.2°C  (low  =  +0.0°C, high = +55.0°C)
                       (crit low =  +0.0°C, crit = +85.0°C)

spd5118-i2c-6-53
Adapter: SMBus PIIX4 adapter port 0 at 0b00
temp1:        +36.8°C  (low  =  +0.0°C, high = +55.0°C)
                       (crit low =  +0.0°C, crit = +85.0°C)

               total       usada       livre    compart.  buff/cache  disponível
Mem.:           15Gi       3,7Gi       4,7Gi        75Mi       7,7Gi        11Gi
```

Both 1024-byte SPD EEPROMs were byte-identical to the backup taken before the first write. The dumps are not published.

## Static checks

- `bash -n` and `systemd-analyze verify`: no errors.
- `dry-run`: every command targets `0x61` or `0x63`.
- Address `0x51` (SPD) is rejected.
- `shellcheck`:

```
bin/ram-rgb-off:30:5: warning: try appears unused. Verify use (or export if used externally). [SC2034]
bin/ram-rgb-off:90:45: note: Double quote to prevent globbing and word splitting. [SC2086]
```

Both findings are intentional: `try` is only the retry counter, and `${pair}` must be split into register and value.

## Not yet tested

- Suspend/resume
- Repeated boots over time

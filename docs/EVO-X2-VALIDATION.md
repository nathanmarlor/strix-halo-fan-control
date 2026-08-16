# EVO-X2 validation: the AXB35-02 register map on a second chassis

**Credit where it's due first.** The fan-control register map in this repo —
`0x33`/`0x34` duty, `0x35`–`0x38` tach, `0x70` package temp — was
reverse-engineered from the Bosgame M5's ACPI DSDT by this project's author.
This document is a **second-chassis confirmation** of that map on the
**GMKtec EVO-X2** (Ryzen AI Max+ 395), plus one new register, two
Linux-side failure modes, and measured numbers from an EVO-X2 unit.

The EVO-X2 and the Bosgame M5 are different chassis from different vendors
built on the **same Sixunited AXB35-02 mainboard**, so the map carrying over
byte-for-byte is a useful (and reassuring) data point rather than a surprise.

The EVO-X2-side prior work is its own story: the EC P-MODE register (`0x31`)
and the read-side register map on that machine were originally
reverse-engineered by **Simon Gonzalez de Cruz (May 2026)**; full details,
scripts, and the deploy recipe live in
[github.com/KyaniteLabs/evo-x2-ec](https://github.com/KyaniteLabs/evo-x2-ec).

## What was confirmed on the EVO-X2

| Register | Meaning (per this repo's DSDT work) | EVO-X2 result |
|---|---|---|
| `0x33` | fan1 duty | **confirmed** — `0x80 \| duty` for manual, `0x00` = firmware auto |
| `0x34` | fan2 duty | **confirmed** — same encoding |
| `0x35`–`0x38` | fan1/fan2 tachometers | **confirmed** — big-endian pairs; the byte at the **lower** offset holds the **high** byte, matching the M5's DSDT packing |
| `0x70` | package temperature (°C) | **confirmed** |

### Tach tearing is real here too

Single reads of a tach pair **tear**: the EC updates the two bytes
non-atomically, so one read can mix a stale byte with a fresh one and produce
garbage RPM. The double-read pattern this daemon uses (read the full EC image
twice ~20 ms apart, accept the value only if both reads agree and are
plausible) is necessary on the EVO-X2 as well — single reads tear on this box
too.

### The one-shot revert law

A single write to `0x33`/`0x34` does **not** stick: the firmware observes
manual overrides and reverts them within seconds (single-digit, measured).
Only continuous re-assertion holds — the daemon's 2 s write interval beats
the revert comfortably. This is why one-shot
`echo ... > /sys/kernel/debug/ec/ec0/io` "tutorials" don't work on these
boxes.

## New register: fan3 tachometer at `0x28`/`0x29`

The EVO-X2 exposes a **third fan tachometer** at `0x28` (high byte) /
`0x29` (low byte), big-endian like the others, with **8000 (`0x1F40`) as a
"no fan" sentinel** (report 0). On the EVO-X2 unit it reads the sentinel —
no physical third fan is present in that chassis — but the register is live
and distinct from `0x35`–`0x38`, which suggests the AXB35 platform reserves
telemetry for a third fan (consistent with sibling projects reporting
three-fan variants of this board family).

## The `ec_sys` write_support silent-drop trap

All reads/writes go through `/sys/kernel/debug/ec/ec0/io` from the kernel
`ec_sys` module. **By default `ec_sys` loads read-only**, and in that state
the debugfs file *looks* writable: writes are **silently discarded** —
`dd of=/sys/kernel/debug/ec/ec0/io` exits **0** with no error. You will
believe the write succeeded; the EC never saw it. This cost real debugging
time twice on the EVO-X2 (once against P-MODE, once against the duty
registers).

Fix: make write support the module default —

```
# /etc/modprobe.d/ec_sys-write.conf
options ec_sys write_support=1
```

Then any `modprobe ec_sys` (by anything, at any time) comes up
write-capable. Verify with `cat /sys/module/ec_sys/parameters/write_support`
(want: `Y`). A write that succeeds **and sticks** (see the revert law) is
the only real proof the trap isn't biting.

## Module-cycling hazard with concurrent EC writers

If the daemon runs **alongside** anything else that touches `ec_sys` and
does the "polite" load-write-unload dance — e.g. a P-MODE enforcement script
that runs `modprobe -r ec_sys; modprobe ec_sys` (no args) after its write —
then every cycle of that script:

1. transiently removes `/sys/kernel/debug/ec/ec0/io` from under the daemon
   (daemon errors, fail-safes to firmware auto), and
2. reloads `ec_sys` **without** `write_support`, after which the daemon's
   writes are **silently discarded** — the daemon looks healthy, logs
   nothing wrong, and the fans are back on the firmware curve.

This exact accident (a module-refcount tug-of-war between a 30 s P-MODE
timer and the 2 s fan daemon) was diagnosed on the EVO-X2. With
`write_support=1` as the module default the downgrade leg can no longer
happen; the transient unload window still exists, so architecturally a
**single EC writer** (or one daemon owning both duty and P-MODE) is the
cleaner end state.

## Measured numbers (EVO-X2, stock firmware)

**Stock auto curve:** saturates at **~60% duty / ~3260 RPM at 90 °C and
above** — the firmware curve simply stops ramping as the package climbs past
90 °C, leaving fan headroom unused exactly where it's needed.

**Fan maxima at 100% duty** (manual, via `0x80|100`):

| Fan | RPM at 100% duty |
|---|---|
| fan1 | ~3480 |
| fan2 | **4539** |

The fans are **asymmetric** — fan2 has ~1000 RPM more headroom than fan1 —
so a single shared duty value is effectively fan1-limited at the top end.
Worth knowing when tuning `CURVE`.

**Daemon + tuned curve vs stock** (105 s sustained GPU generation, peak
package temperature):

| Setup | Peak temp |
|---|---|
| Stock firmware auto curve | 97.5–97.8 °C |
| Daemon + tuned curve | **96.5 °C** |

Honest read: the peak-temperature delta is modest (~1–1.3 °C) on a single
105 s load. The practical wins are the *shape* of the response — defined
quiet idle, earlier ramping as load builds, and full 100% duty engagement
above 82 °C that the stock curve never reaches (it caps at ~60%/~3260 RPM
even at 90 °C+). Longer sustained loads are where the stock curve's
saturation should hurt most; one 105 s load bounds the claim.

## Credits

- **nathanmarlor/strix-halo-fan-control** — the daemon and the
  DSDT-derived register map this document validates.
- **Simon Gonzalez de Cruz (May 2026)** — original reverse-engineering of
  the EVO-X2 EC P-MODE register (`0x31`) and read-side register map, the
  power/thermal validation harness, and the 30 s P-MODE enforcement timer.
- The EVO-X2 register documentation, scripts, and deploy recipe:
  [github.com/KyaniteLabs/evo-x2-ec](https://github.com/KyaniteLabs/evo-x2-ec)
  (MIT).

*Measured on one EVO-X2 unit, August 2026; single-sample thermal peaks, so
ranges are given where observed. Register semantics beyond those listed
above were not characterized; writing unlisted registers is unwritten
territory.*

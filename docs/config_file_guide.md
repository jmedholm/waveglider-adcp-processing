# ADCP Command File Guide

This guide explains the key commands in the Teledyne RDI WorkHorse ADCP configuration file
(`.txt` or `.ENS` command file) and how they relate to the data produced and the processing notebook.

The command file is sent to the ADCP before deployment to configure its behaviour. Understanding
these settings is essential for correctly interpreting the output data.

---

## How to read the command file

Each line is a command followed by a value. Lines beginning with `;` are comments and are ignored
by the instrument. Commands are grouped by subsystem.

Example:
```
; Number of depth cells (1-255)
WN050
```
This sets the number of depth cells (`WN`) to 50.

---

## Water profiling commands — the most important group

These control what the ADCP measures and how.

### `WN` — Number of depth cells
```
WN050   ← 50 depth bins
```
Sets how many depth bins are profiled. Together with cell size (`WS`) and bin 1 distance
(computed from `WF` and pulse length), this determines the total profiling range.

In the notebook: read automatically from FixedLeader byte FL+9.

### `WS` — Depth cell size (cm)
```
WS0200  ← 200 cm = 2 m per bin
```
The vertical extent of each depth bin. Larger cells give more signal but less depth resolution.
For a 300 kHz WorkHorse, 2 m is a standard choice for moderate-range profiling.

In the notebook: read from FL+12–13, converted to metres.

### `WP` — Pings per ensemble
```
WP1     ← 1 ping per ensemble
```
How many acoustic pings are averaged into each ensemble. At `WP1` with `TE00:00:01.00`
(1-second ensemble interval), each ensemble contains a single raw ping.

Averaging multiple pings (`WP` > 1) reduces noise but loses temporal resolution. At `WP1`
the data is noisier but retains the full 1 Hz sampling rate.

In the notebook: read from FL+10–11. Affects interpretation of Percent Good (which is
binary 0/100 at WP1, and meaningful percentages at WP > 1).

### `TE` — Time per ensemble
```
TE00:00:01.00   ← 1 second between ensembles (1 Hz)
TE00:00:04.00   ← 4 seconds between ensembles (0.25 Hz)
```
The interval between successive ensembles. Set `SAMPLING_INTERVAL_S` in the notebook
USER CONFIG to match this value.

### `WF` — Blank after transmit (cm)
```
WF0176  ← 176 cm blanking distance
```
Dead zone immediately after the transmit pulse during which the instrument cannot receive.
This is the minimum distance from the transducer at which valid data can be recorded.
The first valid bin starts beyond this distance (plus half the transmit pulse length).

In the notebook: read from FL+14–15. The bin 1 distance (FL+32–33) already accounts for this.

### `EX` — Coordinate transform
```
EX00000   ← beam coordinates (no transform)
EX11111   ← full Earth coordinates (ENU) with all options enabled
```
Controls whether velocities are stored as raw beam measurements or transformed to a
coordinate system. This is the most important setting for data interpretation.

| Code | Transform | Description |
|---|---|---|
| `EX00000` | None | Raw beam velocities — radial along each beam axis |
| `EX00100` | Instrument | Rotated to instrument frame (X, Y, Z, Error) |
| `EX01000` | Ship | Rotated to ship frame |
| `EX11000` | Earth (ENU) | Rotated to East, North, Up, Error |
| `EX11111` | Earth (ENU) | ENU with tilts, 3-beam solution, and bin mapping enabled |

**Important:** When any transform is applied, the raw beam measurements are not saved.
Only the transformed velocities are stored. The Velocity block has the same structure
regardless, but the meaning of each column (beam) changes completely.

The notebook detects the EX setting per ensemble from FL+25 and splits the dataset
at any changeover point, saving separate NetCDF files for each coordinate system.

**Recommendation:** Record in beam coordinates (`EX00000`) for maximum flexibility.
The coordinate transform can always be applied in post-processing, but raw beam data
cannot be recovered once a transform has been applied.

### `WB` — Bandwidth
```
WB0   ← wide bandwidth (default)
WB1   ← narrow bandwidth
```
Wide bandwidth gives better range resolution (shorter pulse) but more noise.
Narrow bandwidth gives less noise but coarser range resolution.

### `WC` — Correlation threshold
```
WC0   ← no threshold applied (all data kept)
```
Minimum correlation required before a velocity is stored. Setting this to 0 keeps all
data regardless of quality — filtering is then done in post-processing using the
Correlation variable in the NetCDF.

### `WD` — Data output selection
```
WD111 100 000
```
Controls which data types are written to the recorder. The three groups of three digits
correspond to:
- Group 1 (`111`): Velocity, Correlation, Echo Intensity — all enabled
- Group 2 (`100`): Percent Good enabled, Status and P0 disabled
- Group 3 (`000`): P1, P2, P3 disabled

This determines which data blocks appear in the binary file and therefore which
`offset_dict` entries exist in the notebook.

---

## Bottom track commands

These configure the bottom tracking subsystem, which measures the ADCP's velocity
relative to the sea floor (useful for navigation and platform motion correction).

### `BP` — Bottom track pings per ensemble
```
BP0   ← bottom tracking disabled
BP1   ← 1 bottom track ping per ensemble
```
Set to 0 to disable bottom tracking entirely (saves power and memory).

### `BX` — Maximum bottom track depth (dm)
```
BX01000   ← maximum depth 100 m (1000 dm)
```
The maximum depth at which the instrument will attempt to find the bottom.
For a shallow coastal deployment this can be set conservatively.

---

## Control system commands

### `CF` — Flow control
```
CF11110   ← ensemble cycle, ping cycle, binary output, serial output enabled; recorder disabled
CF11111   ← all enabled including recorder
```
The fifth digit controls whether data is written to the internal recorder.
Set to `1` to record data to the ADCP's internal memory card.

### `CL` — Sleep enable
```
CL1   ← sleep and self-deploy mode
```
Allows the instrument to enter low-power sleep between ensembles and to start
recording automatically on power-up without a computer connected.

### `CB` — Baud rate
```
CB811   ← 115200 baud, no parity, 1 stop bit
```
Serial communication settings. The first digit encodes the baud rate:
`8` = 115200 baud.

---

## Environmental commands

These are typically overridden by the instrument's own sensors and are less critical
to set precisely in the command file.

### `ES` — Salinity (ppt)
```
ES35   ← 35 practical salinity units
```
Used internally by the ADCP to compute speed of sound for bin mapping.
This is a fixed setting, not a measurement. Set it to the expected salinity of your
deployment area. For open ocean deployments 35 ppt is standard.

In the notebook: stored as a global attribute in the NetCDF (`salinity_setting = 35`).

### `EA` — Heading alignment (1/100 degree)
```
EA00000   ← no alignment offset
```
Correction for any misalignment between the ADCP and the platform heading reference.
If the ADCP is mounted at an angle relative to the Wave Glider's forward axis, set this
to compensate.

### `EB` — Heading bias (magnetic declination, 1/100 degree)
```
EB00000   ← no bias applied
```
Can be used to apply magnetic declination correction onboard. Left at zero here —
declination correction should be applied in post-processing so it can be updated
if better declination estimates become available.

---

## Recorder commands

### `RE ErAsE` — Erase recorder
```
RE ErAsE   ← erases all data on the internal memory card
```
**Warning:** This command permanently deletes all data on the recorder.
Only send this command when you are ready to start a new deployment and have
confirmed that all previous data has been downloaded.

### `RN` — Deployment name
```
RN  + ADCP_NAME
```
Sets the base filename for data files on the recorder. Files are named sequentially
(e.g. `CONFIG1.ENS`, `CONFIG2.ENS`, ...) when the recorder fills up and starts a new file.

---

## Timing commands

### `TB` — Time per burst
```
TB00:00:00.00   ← burst mode disabled
```
Used for burst sampling (many pings in rapid succession followed by a long sleep).
Set to zero for continuous 1 Hz sampling.

### `TC` — Ensembles per burst
```
TC0   ← burst mode disabled
```
Number of ensembles in each burst. Zero disables burst mode.

---

## System commands

### `PS0` / `PS3` — System configuration display
```
PS0   ← display system configuration
PS3   ← display transformation matrix
```
These commands query the instrument and print configuration information to the
serial terminal. They do not affect data recording. Useful for verifying settings
before deployment.

---

## Common configuration mistakes

**Wrong sampling interval in notebook**  
If `SAMPLING_INTERVAL_S` in the notebook does not match `TE` in the command file,
the gap analysis and dropout rate calculation will be wrong. Check the `TE` command
and set the notebook config to match.

**EX not set to beam coordinates**  
If you want raw beam data, make sure `EX00000` is in the command file.
If `EX` contains any non-zero bits in positions 3–4, a coordinate transform has
been applied and the raw beam measurements are lost. The notebook will still run
correctly — it detects the coordinate system automatically — but beam-coordinate
processing cannot be performed on ENU data.

**Salinity mismatch**  
If `ES` is set far from the actual salinity, the speed of sound used for bin mapping
will be slightly wrong. This introduces a small error in the bin depth assignments
(typically < 1%). For most purposes this is negligible, but for precision work
use the correct regional salinity.

**Recorder not enabled**  
If `CF` ends in `0` (e.g. `CF11110`), data is not written to the internal recorder —
it is instead written to the SMC via WHAM, which is the standard Liquid Robotics setup.
If you intend to use the internal recorder as primary storage, verify the last digit of
`CF` is `1` before deployment.

**Recorder memory full**  
If using the internal recorder (`CF11111`), be aware that it has a fixed capacity. If
the deployment runs longer than expected, the recorder fills up and **stops recording
silently** — the instrument keeps pinging but data is lost. On some firmware versions
a full recorder can also cause the instrument to hang on the next power cycle.

Before every deployment:
- Check available memory with the `RS` command (displays recorder space used/free)
- The `RE ErAsE` command at the start of the config script clears the recorder as a
  precaution, even if the internal recorder is not the primary storage — this prevents
  a leftover full recorder from causing a hang on startup
- Estimate your recording duration: at 1 Hz with 50 cells and all data types enabled,
  a typical ensemble is ~1271 bytes. A 4 GB recorder holds roughly:
  `4,000,000,000 / 1271 ≈ 3,147,000 ensembles ≈ 36 days at 1 Hz`
- If your deployment may exceed capacity, consider increasing `TE` (e.g. `TE00:00:04.00`
  for 4-second sampling reduces data volume by 4×)
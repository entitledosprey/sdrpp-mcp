# Changelog

## Unreleased

### Fixed
- `watch_channel` failed with "Could not bring ... into the passband" for channels wider than
  240 kHz at 2.4 MS/s, including Meshtastic LongFast (250 kHz). Its passband margin is now capped
  at a sixth of the sample rate.

## 2026-10-26

### Fixed
- The DC mask now follows the measured zero-IF DC/LO-leakage hump (`dsp.dc_extent`, 12–150 kHz)
  instead of a fixed ±12 kHz. On the E4000 the hump's skirts reach about ±50 kHz and showed up
  as steady ~10 kHz "signals" either side of every sweep step centre. `band_sweep` lists the
  masked slices in `dc_masked_mhz`; `spectrum_snapshot` reports `dc_masked_hz`.
- An empty rigctl reply (SDR++ starting up, busy or hung) raises a clear `SdrppError` instead of
  `IndexError: list index out of range` from `sdr_status`, `band_sweep` and friends.
- `sdr_launch` writes SDR++'s console output to `sdrpp.log` in the data folder (it went to
  `/dev/null`, so crashes left no trace), reaps the process when it exits, and reports a startup
  crash. `is_running` ignores zombie processes, which used to make a crashed SDR++ look alive.
- `setup_sdrpp.py` collapses the Recorder and Center Probe menus and sets the Rigctl Server's
  VFO to "Radio" if it is blank. Rigctl toggles the probe recorder from its network thread; the
  recorder menu reads its `recording` flag twice per frame, and a flip in between unbalances
  ImGui's item-flag stack and aborts SDR++. A blank VFO made rigctl call an unnamed module
  interface ("Tried to call unknown module interface").

## 2026-10-25

### Fixed
- Long `decode` / `record_audio` / `record_iq` runs no longer exhaust RAM. They held the whole
  2.4 MS/s baseband in memory (a 90 s APRS decode was ~2 GB raw and >10 GB while processing,
  enough to take down a 14 GB laptop). `_channel` now streams 1 s chunks through
  `dsp.ChannelStream` (mixer phase, filter state and decimation phase carried across chunks);
  a 90 s decode peaks around 400 MB.
- `capture_iq` no longer makes two extra full-size copies of the raw buffer.
- One-shot full-band captures (`spectrum_snapshot`, `analyze_signal`) are capped at 10 s.
- `sdr_status` labels the RTL `gain` as SDR++'s gain-table index and adds `gain_db` (E4000 and
  R820T tables); the bare index (12 = 34 dB on the E4000) was easy to misread as dB.

## 2026-10-19

### Added
- `p25_status` and `p25_calls` tools for the companion sdrpp-p25 trunking module (decoder API +
  event log), and a guard that stops retuning tools while that module owns the tuning.

## 2026-10-18

### Added
- `watch_channel`: continuous listening on one channel (up to 15 min) with per-burst time,
  duration and SNR; LoRa detection by dechirping (reports SF); LoRa demodulation via
  gr-lora_sdr (`lora_gr.py`, run under the system python3); MeshCore packet parsing
  (`meshcore.py`): route, hop path, payload type, and adverts with node name, type and
  position. Message bodies stay encrypted. First live run: 27 of 27 packets CRC-valid.
- `sdrpp.IQStream`: background-thread reader on one IQ Exporter connection, so watching
  reaches ~99% coverage (was ~66% with reconnect-per-chunk).
- `tools/sdrtrunk_to_sdrpp.py`: SDRTrunk playlist → SDR++ Frequency Manager import files.
- Configurable folders: `SDRPP_MCP_DATA` (data root, also used by `setup_sdrpp.py` for the
  probe recorder) and `SDRPP_MCP_IMAGES`; images now default to `images/`.

### Fixed
- Watch image now shows the first 40 ms of the burst, so LoRa chirps are visible instead of
  being averaged into a block; colour scale follows the burst peak for strong signals.
- Packets that cross a capture-chunk boundary are carried over instead of being split, and
  the channel mixer keeps a continuous phase across chunks.

## 2026-10-17

### Added
- MCP server for SDR++ (rigctl + IQ Exporter + "Center Probe" recorder for the true centre
  frequency): status, launch, tune, power, spectrum snapshot, band sweep, frequency
  identification, signal analysis and classification, audio/IQ recording, multimon-ng and
  rtl_433 decoding, SQLite logbook with Frequency Manager export.
- `sdr-signal-id` skill with signal catalog, decoder and hardware references.
- MIT license.

### Fixed
- Tools that retune SDR++ to reach a frequency (analysis, recording, decoding) now restore the
  Radio VFO afterwards.
- Retuning lands exactly on the requested centre: SDR++ recentres ~885 kHz off target after an
  out-of-view jump; `_tune_center` approaches from below and learns that offset. Before this,
  a 2 m sweep silently skipped 145.0–145.9 MHz.
- `band_sweep` reports `not_covered` ranges instead of silently leaving gaps.

### Learned
- Frequency calibration against ATSC pilots works well (13 strong pilots agreed within
  ±0.15 ppm); broadcast FM carriers are too noisy for it.
- On the E4000 dongle, steady carriers at multiples of 2.4 MHz and families spaced 4.8/9.6 MHz
  are receiver spurs; they disappear when the centre frequency changes.

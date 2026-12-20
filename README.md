![DreamSourceLab Logo](DSView/icons/dsl_logo.svg)

# DSView

[![CI](https://github.com/Schildkroet/DSView/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/Schildkroet/DSView/actions/workflows/build.yml?query=branch%3Amaster)
[![Latest release](https://img.shields.io/github/v/release/Schildkroet/DSView?label=release)](https://github.com/Schildkroet/DSView/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Schildkroet/DSView/total?label=downloads)](https://github.com/Schildkroet/DSView/releases)
[![License](https://img.shields.io/github/license/Schildkroet/DSView)](COPYING)

DSView is a GUI program for supporting various instruments from [DreamSourceLab](http://www.dreamsourcelab.com), including logic analyzers, oscilloscopes, etc. DSView is based on the [sigrok project](https://sigrok.org).

The sigrok project aims at creating a portable, cross-platform, Free/Libre/Open-Source signal analysis software suite that supports various device types (such as logic analyzers, oscilloscopes, multimeters, and more).

# Changes in this fork

This fork tracks upstream DSView and adds the following.

## Oscilloscope

- **Histogram** — value and period histograms with jitter statistics, from the captured waveform.
- **Channel-to-channel measurement** — phase, delay and skew between two DSO channels.
- **Reference waveforms** — freeze a channel's waveform and overlay it on the live view for comparison.
- **More math operations** — alongside add/subtract/multiply/divide: running integral, derivative, absolute value, square, signed square root, and moving-average low-pass and high-pass with a configurable window.
- **Persistence** — DPO-style display where earlier frames fade out over a configurable time, making jitter and rare glitches visible.
- **Split channels** — give each DSO channel its own row instead of sharing one grid.
- **Y-scale reset**, and a wider calibration range.
- A **demo oscilloscope device**, so the DSO interface can be used without hardware.

## Display and interface

- **Trace and font scaling** — configurable trace font size, plus vertical zoom with `Ctrl+Shift+wheel`. Both persist across sessions.
- **Logic trace appearance** — adjustable signal line width and optional per-channel divider lines.
- **Catppuccin Latte and Frappé themes**, in addition to the existing light and dark ones.
- **German translation.**
- **Sample points** drawn on logic and oscilloscope traces when zoomed in far enough (can be turned off), and faster oscilloscope drawing at long time/div.
- **Logic trace colours** — draw the high and low levels in their own colours, and optionally shade the area under the high levels (the fill colour has an alpha channel).
- **Time bar** — a thin bar above the ruler that stands for the whole capture, to browse and zoom through it.
- **Count time from the capture start** — an option to show the ruler, cursors, time bar and search results from the first sample instead of from the trigger, matching the timestamps in an exported VCD file, whose header comment names the trigger with its sample number and timestamp.
- **Jump to the search and trigger cursors** from the Measurement tab and the ruler's right-click cursor list.
- **Trigger types and keys** — the trigger dock offers Simple, Advanced and Serial as three choices, so the trigger type no longer depends on which tab is showing; types the device can't use are disabled, with the reason below. It shows only the chosen type's controls, and for the simple trigger lists the channels it fires on, with **Clear all**. With the channel headers focused (Tab), Up and Down choose a channel, and R, F, 1, 0 and C set its trigger (rising edge, falling edge, high, low, either edge); X clears it.
- **Parallel bus trigger** — enter a hexadecimal value to trigger on a parallel bus instead of setting each bit. A parallel bus decoder must exist for the bus.
- **Delete data before or after a cursor** — in logic mode, right-click a cursor's label on the ruler or its line over the waveform. DSView asks first, as this can't be undone. The trigger, the other cursors and the decoders' sample ranges move with the data, and cursors in the deleted part are removed. Without the trigger, times count from the first sample. The cut falls on a whole word of 64 samples. From [lucapandolfini/DSView](https://github.com/lucapandolfini/DSView).
- **Cursor bands** — a shaded band and a time/frequency label between each cursor pair, and compact labels when cursors are close together.
- **Measurement box** — hover, edge-count and edge-to-edge measurements in one clear box that stays inside the view.
- **Decoded values** — copy their text with a right-click, see the full text on hover, and row names stay readable on top of the data.
- **Export of decoded data** — choose the separator, or export only the part between two cursors.
- **Event and state search**, and a search in the decoding results that looks at every column.
- **Keyboard zoom** — `[` and `]` zoom, `F` shows the whole capture.
- Smooth scrolling on high-resolution mice and touchpads.
- Tabbed right-hand docks, reworked titlebar, clearer protocol-decoder colours, and an option to skip the save prompt on exit.

## Platform and packaging

- **Ported to Qt6** (Qt5 still builds).
- **Wayland** — fixed window dragging.
- **Continuous builds** for Linux (`.deb` and AppImage) and Windows (portable zip and an Inno Setup installer). The installer also stages the WinUSB driver binding, so a fresh Windows system detects the hardware without manual driver setup; the `.deb` reloads udev rules on install for the same reason.
- **`make deb`, `make uninstall` and `make purge`** for Linux builds from source, see [INSTALL](INSTALL).

## Protocol decoders

- **65C02** — WDC W65C02S, 6502 CPU bus, with a disassembly.
- **MCP230XX** — Microchip 8/16-bit I²C I/O expanders.
- **TMP112** — Texas Instruments I²C temperature sensor.
- **I3C** (SDR mode), **SMBus/PMBus**, **SENT (SAE J2716)**, **DShot** and **HDQ**.
- **MAX7219** daisy-chain support, an optional **I²C glitch filter**, and a much faster **JTAG** decoder.

## Control interface

- **Scripting and agents** — with `--control`, scripts and AI agents can set up a logic analyzer and its trigger, run captures, decode protocols, query the captured data (edges, levels, measurements, pattern search), export VCD, CSV or `.dsl`, and save or open data and configuration files, through the `dsview-ctl` command line tool or JSON-RPC on a local socket. DSView can also run without a window (`--headless`). See [doc/control-interface.md](doc/control-interface.md). Ported from [mrehkopf/DSView](https://github.com/mrehkopf/DSView).

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for the full per-version change list.

# Status

This fork is in active development and usable day to day.

Logic analyzer, oscilloscope and protocol decoder features work as described above. Bug reports and pull requests are welcome.

# Download

Pre-built binaries are published on the [releases page](https://github.com/Schildkroet/DSView/releases) for Linux (`.deb` and AppImage) and Windows.

# Useful links

- [dreamsourcelab.com](https://www.dreamsourcelab.com)
- [kickstarter.com](https://www.kickstarter.com/projects/dreamsourcelab/dslogic-multifunction-instruments-for-everyone)
- [sigrok.org](https://sigrok.org)

# Copyright and license

DSView software is licensed under the terms of the GNU General Public License
(GPL), version 3 or later.

While some individual source code files are licensed under the GPLv2+, and
some files are licensed under the GPLv3+, this doesn't change the fact that
the program as a whole is licensed under the terms of the GPLv3+ (e.g. also
due to the fact that it links against GPLv3+ libraries).

Please see the individual source files for the full list of copyright holders.

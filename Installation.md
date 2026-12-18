# Installation

## Prebuilt executables

Download the files from the
[latest release](https://github.com/santinozunino/tv-firmware-explorer/releases/latest).

### Linux

```bash
chmod +x tvfw tvfw.sh
./tvfw
```

The shell launcher expects `tvfw` to be in the same directory:

```bash
./tvfw.sh
```

The executable is a self-contained Linux x86-64 build. It does not require
Python to be installed.

### Windows

Double-click `tvfw.exe` to open the GUI. To use the CLI, open PowerShell in
the download directory:

```powershell
.\tvfw.exe inspect firmware.bin
```

Windows Defender or a browser may warn about a newly downloaded executable.
Verify the file hash before running it.

## Python installation

The source requires Python 3.9 or newer.

```bash
python3 -m pip install -e .
```

On Windows:

```powershell
py -m pip install -e .
```

The GUI requires Tkinter. On Debian/Ubuntu:

```bash
sudo apt install python3-tk
```

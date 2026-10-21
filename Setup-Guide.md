---
### Contents
* [Windows Python Install](#windows-python-install)
* [Install Trade Dangerous](#install-trade-dangerous)
* [Running Trade Dangerous](#running-trade-dangerous)
* [Get Market Data](#get-market-data)
* [Upgrading](#upgrading)
* [Python 3.14 Warning](#python-314-warning)
* [Solo Stuff](#solo-stuff)
* [Mac/Linux](#maclinux)
* [Virtual Environment Stuff](#virtual-environment-stuff)
* [Troubleshooting](#troubleshooting)
---

# Windows Python Install

On Windows, Trade Dangerous can be installed in either of two supported ways:

- using the packaged Windows installer
- installing Python and then installing TD with `pip`

Both are supported.

## Windows installer

If you want the simplest Windows setup, download the `Windows installer x64` asset from the latest GitHub release and run it.

This install path does **not** require you to install Python yourself.

The Windows installer installs the **GUI version** of Trade Dangerous.

The installer will:

- install Trade Dangerous for normal Windows GUI use
- create a Start Menu shortcut
- optionally create a desktop shortcut

For packaged installs, Trade Dangerous stores its user data under:

```text
%LOCALAPPDATA%\TradeDangerous
```

That includes the local database, config, logs, and GUI state.

If you specifically want to use the CLI on Windows, use the Python/pip install route instead.

## Python and pip

If you prefer the Python route, or if you want to use the TD command-line interface on Windows, first install Python.

At time of writing, the easiest Windows method is the Python Install Manager from Microsoft Store:

https://apps.microsoft.com/detail/9NQ7512CXL7T

You can also install Python directly from python.org:

https://www.python.org/downloads/

Once Python is installed, open a new Command Prompt or PowerShell window and check that it works:

```powershell
python --version
```

or:

```powershell
py --version
```

If one of those reports Python 3.12 or newer, continue.

# Install Trade Dangerous

This section applies to the Python/pip route.

Once Python is installed, install TD with `pip`:

```powershell
pip install --upgrade tradedangerous
```

If `pip` is not available as a command, use:

```powershell
python -m pip install --upgrade tradedangerous
```

or:

```powershell
py -m pip install --upgrade tradedangerous
```

After a normal `pip` install, the commands you use are:

```bash
trade
tradegui
```

This route gives you both the CLI and the GUI.

If you used the packaged Windows installer, this step has already been taken care of for you.

# Running Trade Dangerous

How you start TD depends on how you installed it.

## If you used the Windows installer

Start Trade Dangerous from the Start Menu.

If you chose the desktop shortcut during install, you can start it from there instead.

This is the packaged GUI install.

## If you used pip

Run either:

```bash
trade
```

or:

```bash
tradegui
```

For `pip` installs, Trade Dangerous normally stores its data relative to the folder you run it from, unless you tell it otherwise.

For that reason, it is a good idea to create a folder just for TD and run it from there.

Examples:

- Windows: `C:\TradeDangerous`
- Mac / Linux: `~/TradeDangerous`

## If you are running from source

If you are running TD directly from a source checkout, use:

```bash
python trade.py
```

or:

```bash
python tradegui.py
```

## Check that it works

For `pip` installs, open a terminal in your chosen TD folder and run:

```bash
trade --help
```

You can also check that the GUI starts:

```bash
tradegui
```

If both of those work, TD is installed correctly.

For the packaged Windows installer, just start the GUI from the Start Menu or desktop shortcut and confirm that it opens cleanly.

# Get Market Data

Before TD can do anything useful, you need some data.

For nearly all users, the recommended method is the included `eddblink` import plugin.

## CLI instructions

For a normal update:

```bash
trade import -P eddblink
```

For a fuller refresh, we normally recommend skipping the vendor tables unless you specifically need them:

```bash
trade import -P eddblink -O all,skipvend
```

`skipvend` avoids rebuilding the ShipVendor table, which can take a long time and is not needed by most users.

If you specifically want vendor data, leave out `skipvend`:

```bash
trade import -P eddblink -O all
```

## Or use the import tool in the GUI

If you prefer the GUI, start `tradegui` and use the Import tool there.

The normal GUI default is:

```text
all,skipvend
```

That is the sensible choice for most users.

# Upgrading

How you upgrade TD depends on how you installed it.

## Windows installer users

Download and run the newer `Windows installer x64` release asset.

## pip users

Upgrade with:

```bash
pip install --upgrade tradedangerous
```

If `pip` is not available as a command, use:

```powershell
python -m pip install --upgrade tradedangerous
```

or:

```bash
python3 -m pip install --upgrade tradedangerous
```

# Python 3.14 Warning

This section only matters if you are using the Python/pip install route.

If you install or upgrade to Python 3.14, you must also upgrade Trade Dangerous to version **12.17.1 or later** using the upgrade method above.

If you followed the instructions on this page after time of writing, you should already be fine and do not need to worry about this.

# Solo Stuff

Some Commanders prefer not to use crowd-sourced market data, and want a TD database built only from their own travels.

If that is you, first build the base reference data without importing shared listings:

```bash
trade import -P eddblink -O all,solo
```

For ongoing personal market updates, the recommended modern approach is to use:

- [Elite Dangerous Market Connector (EDMC)](https://github.com/EDCD/EDMarketConnector)
- [UpdateTD](https://github.com/bgol/UpdateTD)

Legacy `.prices` import still works, but it is now a deprecated workflow.

# Mac/Linux

Trade Dangerous is cross-platform.

On Mac or Linux, install Python 3.12 or newer using your preferred package manager or python.org, then install TD with `pip`:

```bash
python3 -m pip install --upgrade tradedangerous
```

### Linux GUI users

Trade Dangerous uses NiceGUI with pywebview for its graphical interface. On Linux, pywebview requires an additional native window backend, either Qt or GTK.

To install the Qt dependencies, run:

```bash
python3 -m pip install "pywebview[qt]"
```

This is only necessary for the native GUI (`tradegui`). The command-line interface (`trade`) and browser mode (`tradegui --browser`) do not require these additional dependencies.

You then run TD with:

```bash
trade
```

or:

```bash
tradegui
```

If you are unsure what you are doing, do not replace your system Python. Install a separate Python version for your own use, or use a venv, pipx or uv.

# Virtual Environment Stuff

Using a virtual environment is recommended if you already use Python for other things, but it is not required for most users.

## Windows

```powershell
py -m venv td-venv
td-venv\Scripts\activate
pip install --upgrade tradedangerous
```

## Mac / Linux

```bash
python3 -m venv td-venv
source td-venv/bin/activate
pip install --upgrade tradedangerous
```

When using a virtual environment, remember that you must activate it before running `trade` or `tradegui`.

# Troubleshooting

Check these first:

- If you used the Windows installer, did you start TD from the Start Menu or desktop shortcut?
- If you want to use the CLI on Windows, did you use the Python/pip install route rather than the packaged GUI installer?
- If you used Python/pip, are you using Python 3.12 or newer?
- If you are using Python 3.14, have you upgraded TD to 12.17.1 or later?
- Did `pip install --upgrade tradedangerous` complete successfully?
- If you are using the pip/source route, are you running TD from the folder where you want it to keep its data?
- Have you imported data yet with `trade import -P eddblink` or the GUI import tool?

For help on specific commands, use `--help`, for example:

```bash
trade --help
trade import --help
trade run --help
trade buy --help
```

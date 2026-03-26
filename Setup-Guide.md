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

Trade Dangerous requires Python 3.10 or newer.

For most Windows users, the easiest way to install Python is to use the Python Install Manager from Microsoft Store:

https://apps.microsoft.com/detail/9NQ7512CXL7T

You can also install Python directly from python.org:

https://www.python.org/downloads/

At time of writing, the normal Python Install Manager workflow looks like this:

1. Start Python Install Manager
2. When asked whether to add the commands directory to `PATH`, answer `Y`
3. When asked whether to install CPython now, answer `Y`
4. When asked whether to view online help, answer `N`

At time of writing, this installs Python 3.14.

Once the install is complete, open a new Command Prompt or PowerShell window and check that Python works:

```powershell
python --version
```

or

```powershell
py --version
```

If one of those reports Python 3.10 or newer, continue.

# Install Trade Dangerous

Once Python is installed, install TD with `pip`:

```bash
pip install --upgrade tradedangerous
```

If `pip` is not available as a command, try one of these instead:

```powershell
python -m pip install --upgrade tradedangerous
```

```bash
python3 -m pip install --upgrade tradedangerous
```

After a normal `pip` install, the commands you use are:

```bash
trade
tradegui
```

You do **not** need separate installations for the CLI and the GUI.

# Running Trade Dangerous

Trade Dangerous stores its database and related files in the folder you run it from, unless you tell it otherwise.

For that reason, it is a good idea to create a folder just for TD and run it from there.

For example:

- Windows: `C:\TradeDangerous`
- Mac / Linux: `~/TradeDangerous`

Open a terminal in that folder and run either:

```bash
trade
```

or

```bash
tradegui
```

`trade` starts the command-line version.

`tradegui` starts the GUI.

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

`skipvend` avoids rebuilding the ShipVendor and UpgradeVendor tables, which take a long time and are not needed by most users.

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

That is the recommended choice for most users.

# Upgrading

To upgrade Trade Dangerous later, use:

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

## Mac

Install Python 3.10 or newer from:

https://www.python.org/downloads/

or by using your preferred package manager.

Then check that it works:

```bash
python3 --version
```

Install TD with:

```bash
python3 -m pip install --upgrade tradedangerous
```

Then run:

```bash
trade
```

or:

```bash
tradegui
```

## Linux

Install Python 3.10 or newer, along with `pip`, using your distribution's package manager.

Then check that it works:

```bash
python3 --version
```

Install TD with:

```bash
python3 -m pip install --upgrade tradedangerous
```

Then run:

```bash
trade
```

or:

```bash
tradegui
```

If you are unsure what you are doing, do not replace your system Python. Install a separate Python version for your own use.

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

- Are you using Python 3.10 or newer?
- If you are using Python 3.14, have you upgraded TD to 12.17.1 or later?
- Did `pip install --upgrade tradedangerous` complete successfully?
- Are you running TD from the folder where you want it to keep its data?
- Have you imported data yet with `trade import -P eddblink` or the GUI import tool?

For help on specific commands, use `--help`, for example:

```bash
trade --help
trade import --help
trade run --help
trade buy --help
```

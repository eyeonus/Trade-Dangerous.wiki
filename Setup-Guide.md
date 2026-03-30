# Windows Install

On Windows, Trade Dangerous can be installed in either of two supported ways:

- using the packaged Windows installer for the GUI
- installing Python and then installing TD with `pip`

## Windows Installer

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

## Python And pip

If you prefer the Python route, or if you want to use the TD command-line interface on Windows, first install Python.

At time of writing, the easiest Windows method is the Python Install Manager from Microsoft Store:

https://apps.microsoft.com/detail/9NQ7512CXL7T

You can also install Python directly from python.org:

https://www.python.org/downloads/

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

# Troubleshooting

Check these first:

- If you used the Windows installer, did you start TD from the Start Menu or desktop shortcut?
- If you want to use the CLI on Windows, did you use the Python/pip install route rather than the packaged GUI installer?
- If you used Python/pip, are you using Python 3.10 or newer?
- If you are using Python 3.14, have you upgraded TD to 12.17.1 or later?
- Did `pip install --upgrade tradedangerous` complete successfully?
- If you are using the pip/source route, are you running TD from the folder where you want it to keep its data?
- Have you imported data yet with `trade import -P eddblink` or the GUI import tool?

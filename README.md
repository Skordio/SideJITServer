# SideJITServer
This project allows you to start a server that wirelessly or via USB gives you JIT for iOS 17+ on Windows/macOS/Linux if you use the correct newer pymobiledevice3 version.

## How to get this running (Run with Administrator!)

### Option 1: Python install

Dependencies live in `pyproject.toml` and are locked in `uv.lock`.

#### With uv (recommended)
```sh
# Install uv if you don't have it: https://docs.astral.sh/uv/getting-started/installation/
uv sync

# Run inside the project, without activating anything
uv run SideJITServer --version
```
`uv sync` creates `.venv` and installs the exact versions from `uv.lock`.
Run `uv sync` again after pulling changes that touch `pyproject.toml` or `uv.lock`.

#### Day-to-day running with uv

Run from the project directory, in a terminal **opened as Administrator** (macOS/Linux: prefix with `sudo`).

```sh
# First run, or after re-pairing the device
uv run SideJITServer --pair

# Every run after the device is paired
uv run SideJITServer
```

`uv run` finds the project from the nearest `pyproject.toml` and uses the locked `.venv`, so there is no activation
step and no need to activate before running. Activating a venv is only needed if you call `SideJITServer` directly.

The device must be connected over USB. `--pair` waits for a device to appear, so it can sit on `No devices..` until
you plug one in and tap Trust This PC. Once running, the server prints its address (for example
`http://192.168.0.6:8080`); use that address in the shortcut below.

Useful flags:

```sh
uv run SideJITServer -vv        # verbose / debug logging
uv run SideJITServer -P 8090    # use a different port if 8080 is taken
uv run SideJITServer -i         # enable the all_apps debug route
uv run SideJITServer --help     # all options
```

#### With plain pip
```sh
python3 -m venv venv # Run inside SideJITServer directory!

# Activate Python venv

# macOS
. ./venv/bin/activate

# Windows but using Powershell
.\venv\Scripts\Activate.ps1

# Windows but using Command Prompt/CMD
.\venv\Scripts\Activate.bat

# Now let's install the package and its dependencies (Make sure you're still inside venv!)
pip3 install -e .

# Let's see if everything works (Make sure you're still inside venv!)
SideJITServer --version
# Output should show SideJITServer!
```

Or use PyPI
```sh
python3 -m venv venv
# Activate venv..

pip3 install SideJITServer
SideJITServer --help
```

### Option 2: Direct download (if available)
Go to the latest [GitHub Release](https://github.com/nythepegasus/SideJITServer/releases/latest) and check if there are executable downloads, such as `SideJITServer-windows-x86_64.exe`, depending on your OS and your architecture. If there is no attached executable, you might find one in the [GitHub Actions](https://github.com/nythepegasus/SideJITServer/actions/workflows/compile.yml?query=is%3Asuccess) if a recent build worked and did not expire.

Download the correct executable, and run it as Administrator from your terminal or Powershell following the directions below. If you are on Mac or Linux, you must first run `chmod +x ./(your downloaded .bin file)` before executing the file with sudo.

Python is not necessary for this approach.


## How to use SideJITServer?
- Make sure your device is connected!
- Make sure you're still inside the venv, if applicable (not needed when using `uv run`)!
- Common Knowledge
  
Now run `SideJITServer --pair` and on your PC make sure you click on Trust this PC!
Also it will show you a prompt to continue just type "y"

### Usage

#### MacOS

##### 1. Run the server

```sh
# First run
sudo SideJITServer --pair
# Consecutive runs once paired
sudo SideJITServer
```

You should see an output similar to this.

<img width="602" alt="image" src="https://github.com/user-attachments/assets/fef15573-5a51-4a20-ada3-074f1c7f9765">

##### 2. Install / Run the shortcut

<b><p align="center">Install [this](https://www.icloud.com/shortcuts/b0ffc9c3f0e74e7a8f8052c89fa322cf) shortcut❗</p></b>

After that it's going ask you to put on your device's UDID, Go to your PC and see your local ipaddress mine is `192.168.0.6:8080` and on your phone go to that (your local address) and copy the one beside `usbmux` (example : `00001111-000A1100A11101A`)

Now it's gonna ask you for `SideJIT` Server address! Just type in the address you used earlier to access the device's UDID

for example : `http://192.168.0.6:8080` <b>(You must include the http and not include / at the end!)</b>

Now run the shortcut!

It going to ask you to allow to access your local ip address just click allow!

Now select the application that you want to give JIT access to and you're done! (it might ask for notification permissions). 
It is recommended that you allow so you see if the JIT fail or succeed.

Happy JITing! :3

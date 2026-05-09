<show-structure/>

# ESP-IDF Setup

This section describes how to set up the [ESP-IDF](Espressif.md#esp-idf-framework) development environment for
building and running applications on ESP32 SoCs.

Setup with ESP-IDF Installation Manager is recommended. The instruction for the manual setup is for legacy purposes
only.

## Setup with ESP-IDF Installation Manager

This section demonstrates how to set up the [ESP-IDF](Espressif.md#esp-idf-framework) **v5.5.4** development environment
using [ESP-IDF Installation Manager](https://dl.espressif.com/dl/eim/)

### Install ESP-IDF Installation Manager

1. Add repository

```bash
echo "deb [trusted=yes] https://dl.espressif.com/dl/eim/apt/ stable main" | sudo tee /etc/apt/sources.list.d/espressif.list
sudo apt update
```

2. Install GUI (includes CLI)

```bash
sudo apt install eim
```

### Install ESP-IDF v5.5.4

1. Open ESP-IDF Installation Manager from the application menu or by running `eim` in the terminal.
![ESP-IDF Installation Manager Welcome Screen](../images/automation/esp-idf-eim-welcome-screen.png)

2. Click "Custom Installation" OR click "Load Configuration" and use the `eim_config.toml` configuration file located in the project's dev folder.
![ESP-IDF Installation Manager Installation](../images/automation/esp-idf-eim-installation.png)

3. Select the target chips.
![ESP-IDF Installation Manager Custom Installation Select Target Chips](../images/automation/esp-idf-eim-custom-installation-select-target-chips.png)

4. Select the ESP-IDF version.
![ESP-IDF Installation Manager Custom Installation Select ESP-IDF Versions](../images/automation/esp-idf-eim-custom-installation-select-esp-idf-versions.png)

5. Select the ESP-IDF features.
![ESP-IDF Installation Manager Custom Installation Select ESP-IDF Features](../images/automation/esp-idf-eim-custom-installation-select-esp-idf-features.png)

6. Select the tools to install.
![ESP-IDF Installation Manager Custom Installation Select Tools](../images/automation/esp-idf-eim-custom-installation-select-tools.png)

7. Select the installation path.
![ESP-IDF Installation Manager Custom Installation Select Installation Path](../images/automation/esp-idf-eim-custom-installation-select-installation-path.png)

8. Click "Start" to run the installation.
![ESP-IDF Installation Manager Custom Installation Start](../images/automation/esp-idf-eim-custom-installation-start.png)

9. Wait for the installation to complete. The progress of each step is shown in the terminal output.
![ESP-IDF Installation Manager Custom Installation Start Progress](../images/automation/esp-idf-eim-custom-installation-start-progress.png)

10. Installation is complete.
![ESP-IDF Installation Manager Installation Complete](../images/automation/esp-idf-eim-installation-complete.png)

Next Steps:

1. activate the IDF environment
```bash
source ~/.espressif/tools/activate_idf_v6.0.1.sh
```

2. Build your project:
```bash
idf.py build
```

## Manual Setup

This section demonstrates how to set up an older version of the [ESP-IDF](Espressif.md#esp-idf-framework) **V5.3.2**
development environment.

This project uses [ESP-IDF v5.3.2](https://docs.espressif.com/projects/esp-idf/en/v5.3.2/), locked to
commit [fb25eb0](https://github.com/espressif/esp-idf/commit/fb25eb02ebcf78a78b4c34a839238a4a56accec7).

### Step 1: Install Prerequisites

The following packages are required for the ESP-IDF development environment:

```Bash
sudo apt-get install git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
```

`idf.py` uses `#!/usr/bin/env python` in its shebang, which expects the `python` command to be available. On Ubuntu
20.04 and later, `python` is not included by default, as Python 2 has been deprecated. Check with:

```bash
which python
which python3
```

If `python` is missing, a symlink can be created to point to `python3`:

```bash
sudo ln -s /usr/bin/python3 /usr/bin/python
```

### Step 2: Get ESP-IDF

```Bash
mkdir -p ~/esp
cd ~/esp
git clone -b release/v5.3 --recursive https://github.com/espressif/esp-idf.git esp-idf-5.3
cd ~/esp/esp-idf-5.3
git checkout fb25eb02ebcf78a78b4c34a839238a4a56accec7
```

### Step 3: Set up the Tools

For newer versions of Ubuntu, the `install.sh` script may not work as expected because `

ESP-IDF provides a script `install.sh` that installs the required tools such as the compiler, debugger, Python packages,
etc.:

```Bash
./install.sh all
```

### Step 4: Create get_idf Alias

ESP-IDF provides a script `export.sh` that sets environment variables so the tools are usable from the command line. The
script sets IDF_PATH, updates PATH with ESP-IDF tools, verifies Python compatibility, and enables idf.py
auto-completion.

Create an alias for executing export.sh by adding the following line to `~/.bashrc` file:

```Bash
alias get_idf='. $HOME/esp/esp-idf-5.3/export.sh'
```

### Step 5: Refresh Configuration

Restart your terminal session or run:

```Bash
source ~/.bashrc
```

Now, running `get_idf` will set up or refresh the esp-idf environment in any terminal session.

![get_idf output](esp-idf-v5-4.jpg){ thumbnail="true" width="500" }

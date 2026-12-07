# Notes for agents setting up Rigbox

This is the Steinmetz Lab fork of cortex-lab/Rigbox. Open pull requests against SteinmetzLab/Rigbox, not cortex-lab/Rigbox: GitHub defaults a fork's pull request to the upstream repository, so check the base repository.

## Timeline PC

A Timeline PC runs `tl.mpepListenerWithWS` (in `cortexlab/+tl`) with no stimulus server. It records the NI-DAQ inputs and tells mmmGUI, over a WebSocket on port 2014, when to start and stop. These notes come from setting up dragontail with MATLAB R2019b on 2026-12-07.

### Requirements

- Data Acquisition Toolbox and its NI-DAQmx support package, from Add-On Explorer.
  - A PC has one NI-DAQmx driver version, shared by every program on it, pyRigbox included. If the support package offers to install or replace the driver, tell the person and keep the installed version unless they decide otherwise.
  - MathWorks lists NI-DAQmx 18.5 for R2019b; dragontail runs 18.5.
- GUI Layout Toolbox v2.3, from Add-On Explorer.
- Psychtoolbox, below. `addRigboxPaths` says only the stimulus computer needs it, but `tl.bindMpepServerWithWS` calls `KbName` and the `KbQueue` functions, so Timeline fails without it.

### Psychtoolbox

Don't use `installRigboxReqs` for Psychtoolbox: its `DownloadPsychtoolbox.m` uses Subversion, which GitHub no longer serves.

1. Ask the person to download Psychtoolbox 3.0.16 as a zip from the Psychtoolbox-3 releases on GitHub. Versions 3.0.20 and later need a paid license key.
2. Extract only the zip's `Psychtoolbox` folder to `C:\toolbox\Psychtoolbox`. Extracting the whole zip fails on Windows' 260-character path limit.
3. Install GStreamer for MSVC x64 1.16 with the Complete setup type. dragontail uses `gstreamer-1.0-msvc-x86_64-1.16.3.msi`. Check the file's SHA-256 against the published value before running it.
4. Run `C:\toolbox\Psychtoolbox\PsychContributed\vcredist_x64_2015-2019.exe`, the Visual C++ runtime that Psychtoolbox ships.
5. Have the person restart MATLAB and run `cd C:\toolbox\Psychtoolbox` and then `SetupPsychtoolbox`.

To check it: `PsychtoolboxVersion` returns `'3.0.16'` and `KbName('esc')` returns `27`.

### Hardware file

Timeline's inputs come from the rig's `hardware.mat`, written by `config_script.m` in the rig's config folder on the server. Running `config_script` replaces `hardware.mat` and its backup on the server, so ask the person before running it.

### Running Timeline

1. Run `addRigboxPaths`. It should print no warnings.
2. Run `tl.mpepListenerWithWS`.
3. Start mmmGUI in another MATLAB, and click Listen.

Keys in the MATLAB window that runs the listener:
- `m` starts a manual Timeline recording.
- `m` again stops it.
- `Esc` quits the listener.

Keep Timeline in its own MATLAB. In dragontail's first test, Timeline repeatedly warned "clocking pulse not detected - probably lagging more than one data chunk", and stopping it was slow. Its chrono line flipped every 0.6 to 1.7 s instead of every 0.5 s, and no samples were lost.

Two possible causes, neither confirmed:
- mmmGUI encoding video in the same MATLAB.
- The listener's loop, which yields to DAQ callbacks only once every 0.2 s (`pause(1e-3)` in `bindMpepServerWithWS.m`).

### MATLAB start folder

To make MATLAB open in the Rigbox folder however it's started, go to Home > Preferences > MATLAB > General > Initial working folder, choose Specified folder, and enter the Rigbox folder. Shortcuts that set "Start in" are skipped when the person starts `matlab.exe` from a pin or from Windows search.

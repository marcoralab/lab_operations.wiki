This document contains the current procedures for getting started after joining the lab. We may simplify or modify these procedures over time.

# Training

Various training slides and modules may either be useful to new members or required for the use of our data and resources. These training modules must be completed before you can access Minerva, our supercomputing cluster.

## Required

1.  Please complete HIPAA training on [CITI](https://www.citiprogram.org/) and [PEAK](https://peak.mountsinai.org/)
1.  Read the [Minerva quick-start guide](https://labs.icahn.mssm.edu/minervalab/minerva-quick-start/)
1.  [Read](http://linuxcommand.org/lc3_lts0090.php) or [watch a video](https://www.youtube.com/watch?v=BmVmJi5dR9c) about file permissions. Further information is provided on the lab wiki. If you have already completed such a training, please just skim the article and make sure everything is familiar.

## Optional

We suggest you at least skim all of the [Minerva documentation.](https://labs.icahn.mssm.edu/minervalab/documentation/). Please ***do not*** use web services without talking to Brian.

We also highly recommend either watching [Minerva training sessions](https://labs.icahn.mssm.edu/minervalab/resources/the-minerva-user-group-and-training-classes/) or reading the slides. Recommended trainings include the following:

*   Introduction to Minerva
*   LSF Job Scheduler
*   Singularity Containers

# Forms and Sign-ups

You need to fill out the following forms to access Minerva. For these forms, use the following unless otherwise specified:

**_Your PI full name (or "Your PI / Group"):_** Alison Goate<br>
**_Project Name:_** LOAD

1.  Sign up for [Minerva Access](https://acctreq.hpc.mssm.edu/)
1.  Sign the [Minerva HIPAA form](https://hipaaforms.hpc.mssm.edu/). Select "Minerva User" in the drop-down.

# Lab computer setup

## Macintosh Computer

Most computational scientists in the Goate and Marcora laboratories use Macs for everyday computing. We do this because commercial desktop applications such as Microsoft® Office are available, but the Unix-based operating system makes it easy to interface with Minerva, use similar commands, and run non-commercial software. The following guide mostly contains _recommendations_ for setting up your computer, but there are some requirements.

### Basic Requirements

The following requirements must be followed, regardless of personal preferences:

#### Encryption

Encrypt your mac with FileVault. You should have enabled this during setup, but check the setting in *System Preferences* > *Security & Privacy* > *FileVault*. It should look like this:

[[https://github.com/marcoralab/lab_operations/blob/main/wiki_resources/screenshots/prefs_filevault_enabled.png|alt=Screenshot of preferences with FileVault enabled]]

If it looks like this, click the lock, authenticate and press "Turn On FileVault...". We recommend creating a recovery key and storing it securely in a password manager or a printout instead of using iCloud to unlock the disk.

[[https://github.com/marcoralab/lab_operations/blob/main/wiki_resources/screenshots/prefs_filevault_disabled.png|alt=Screenshot of preferences with FileVault disabled]]

#### VPN Software

Multiple VPN clients exist for MacOS, but we recommend F5Access, available [here](https://apps.apple.com/us/app/f5access/id1243219105?mt=12)

Once installed, run it, click "F5 Access" in the menu bar, then click "Manage VPN Configurations." Add a configuration as shown below, substituting your username.

[[https://github.com/marcoralab/lab_operations/blob/main/wiki_resources/screenshots/f5access.png|alt=Screenshot of f5access config]]

#### Xcode Command Line Tools

The Xcode Command Line Tools include compilers and git. You will need them to do basically anything on the command line. They should take about 8-30 minutes to install, and will unfortunately also install all of Xcode. Run the following to install them:

```zsh
xcode-select --install
```

### SSH

#### Accessing your desktop/laptop

Optionally, enable SSH through *System Preferences* > *Sharing* > *Remote Login*. Only do this if you want to access your computer from Minerva or another computer at Sinai.

### SSH config file

[Automated setup scripts](#setup-with-automated-scripts) will create a ssh configuration file if one does not already exist.

If you already have a `.ssh/config` or want to do things manually, see the extra setup info page.

## Linux

This document is incomplete for Linux because it is not commonly used in the lab. Talk to Brian before using linux.

Make sure that your filesystem is encrypted, however your distribution handles that.

There is no supported VPN client for Linux. You will need to [connect through your web browser](https://dcsmsvpn.mssm.edu/my.policy).

There is no need to install a package manager, since one already comes with almost all distributions.

## Windows

Make sure device encryption or bitlocker is enabled. Instructions are [here](https://support.microsoft.com/en-us/windows/turn-on-device-encryption-0c453637-bc88-5f74-5105-741561aae838).

Download and install the VPN client using [these instructions](https://itsecurity.mssm.edu/vpn-tunnel-with-f5bigclient/).

Use the Windows Subsystem for Linux to access Minerva and perform local analyses. Unfortunately, WSL does not currently support graphical applications on Windows 10.

### WSL

To install WSL and Ubuntu on either Windows 10 or 11, do the following:

- Open PowerShell (Select *Start*, type *PowerShell*, right-click *Windows PowerShell*, and then select *Run as administrator*. Instructions from [this tutorial](https://docs.microsoft.com/en-us/windows/wsl/tutorials/gui-apps).)
- Run this command to install WSL and ubuntu: `wsl --install -d ubuntu`

More detailed tutorials can be found [here for windows 10](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10) and [here for windows 11](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support).

### Terminal

Use the Windows Terminal to start VSCode, do local analyses, and access Minerva.

You can get it [from the windows store](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701).

# Automated Setup

We have automated scripts to download and install Anaconda, along with config files and scripts.

If you are running the scripts on Minerva, they will fail on the login node. Please start an interactive job to run them:

```bash
ml proxies
bsub -P acc_LOAD -q premium -R span[hosts=1] -R rusage[mem=16000] -W 240 -n 1 -Is $SHELL
```

For most shells, run the following:

```bash
bash <(curl -s https://raw.githubusercontent.com/marcoralab/lab_operations/main/scripts/setup.sh)
```

For fish shells, run this command:

```fish
bash (curl -s https://raw.githubusercontent.com/marcoralab/lab_operations/main/scripts/setup.sh | psub)
```

## Github

You should already have installed `gh` on both your computer and on Minerva. In order to make the command and `ssh`-based authentication active on each, run `gh auth login -p ssh --hostname Github.com` on both. 

When you are prompted, select your public SSH key, and select "Login with a web browser". It will likely say it failed to open a web browser on minerva, so go to https://github.com/login/device and enter the 6 digit one-time code provided on the console.

Then you can use the `gh` API to interact with github repositories.
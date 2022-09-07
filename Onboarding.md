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

### Homebrew

We recommend using Homebrew to manage packages on your mac from the command line

Install it by running the following:

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then install the packages you will need in the lab.

```
brew install vim gh wget
```

### SSH

#### Accessing your desktop/laptop

Optionally, enable SSH through *System Preferences* > *Sharing* > *Remote Login*. Only do this if you want to access your computer from Minerva or another computer at Sinai.

### SSH config file

[Automated setup scripts](#setup-with-automated-scripts) will create a ssh configuration file if one does not already exist.

If you already have a `.ssh/config` or want to do things manually, see [here.](#local-config-file)

### SSHFS configuration

First you must enable system extensions (if you have an M1 mac only!):

1. Shut down your computer.
1. Hold down your power or touchID button until you enter system recovery.
1. Log in to system recovery.
1. Select "Startup Security Utility" from the "Utilities" menu.
1. Select reduced security to allow system extensions

Restart, and do not restart again until you have run all other steps

1. Download MacFUSE (optional) and SSHFS from [here](https://osxfuse.github.io)
1. Install MacFUSE. Don't forget to enable the system extension/kext (run `brew install --cask macfuse` to use homebrew)
1. Install SSHFS (not currently available on homebrew)
1. Run the configuration script in the scripts directory of this repo `scripts/prep_sshfs.sh`. You can just type `prep_sshfs.sh` if you have run the [automated setup scripts](#setup-with-automated-scripts)
1. Restart your computer

Now you should be able to connect/reconnect to Minerva by running `mc` and unmount by running `mu`.

## Linux

This document is incomplete for Linux because it is not commonly used in the lab. Talk to Brian before using linux.

Make sure that your filesystem is encrypted, however your distrubution handles that.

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

# Setup on both desktop/laptop and Minerva

## Github

You should already have installed `gh` on both your computer and on Minerva. In order to make the command and `ssh`-based authentication active on each, run `gh auth login -p ssh --hostname Github.com` on both. 

When you are prompted, select your public SSH key, and select "Login with a web browser". It will likely say it failed to open a web browser on minerva, so go to https://github.com/login/device and enter the 6 digit one-time code provided on the console.

Then you can use the `gh` API to interact with github repositories.

# Setup with automated scripts

We have automated scripts to download and install Anaconda, along with config files and scripts.

If you are running the scripts on Minerva, they will fail on the login node. Please go to the download node and increase your thread limit to run them:

```bash
ssh li03c01
ulimit -u 8096
```

For most shells, run the following:

```bash
bash <(curl -s https://raw.githubusercontent.com/marcoralab/lab_operations/main/scripts/setup.sh)
```

For fish shells, run this command:

```fish
bash (curl -s https://raw.githubusercontent.com/marcoralab/lab_operations/main/scripts/setup.sh | psub)
```

Instructions are below if you want to do things manually.

## Anaconda

Anaconda is a package management software that allows you to install Python, R and command-line software. You can make individual environments tailored to specific needs or to prevent software version conflicts. More information can be found [here](https://docs.conda.io/projects/conda/en/latest/)

Anaconda can be *very* slow to install or update packages, so we use a faster alternative tool with the same commands in order to install packages. More information about [Mamba can be found here.](https://github.com/mamba-org/mamba#readme)

### Minerva

First copy the `.condarc` file in the config_files directory of the repo to your home directory.

Create Anaconda package and environment directories in your work directory:

```bash
mkdir -p /sc/arion/work/$USER/conda/envs
mkdir -p /sc/arion/work/$USER/conda/pkgs
```

#### Preventing base from running

Run this to not load the base environment by default:

```
printf "\n\nauto_activate_base: false\n" >> ~/.condarc
```

#### Installing

Then install miniconda3.

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

When you are prompted, enter the following as the installation prefix:

```
/sc/arion/work/$USER/conda/miniconda3
```

Make sure you initialize your conda installation at the end.

Then create your default conda environment, using the current version of python as the name (e.g. if python 3.11 is the current version, `-n py3.11` instead of `-n py3.10`:

```
. ~/.bashrc # reload your bashrc to make conda work
conda activate base # activate base environment
conda install -y mamba # install mamba for faster installation
mamba init
# finally create your new environment
mamba create -y -n py3.10 python=3.10 snakemake ipython ipdb jupyterlab biopython visidata miller flippyr mamba gh git code-server vim radian
conda activate py3.10 # and activate it
```

then set it up to load automatically:

```
printf "\n\n conda activate py3.10\n" >> ~/.bashrc
```

You can also optionally use anaconda to control your R installation.

To do that, you can either install in your current standard env (`mamba install`) or make an R specific env (`mamba create -n R4.1`)

```
mamba create -n R4.1 r-base=4.1 r-essentials r-languageserver 
```

### MacOS computer

First copy the `config_files/local.condarc` from this repo to `~/.condarc` on your mac. That will allow you to install packages on your mac without specifying channels. If you don't need to do that, don't bother.

Then install miniconda3.

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
bash Miniconda3-latest-MacOSX-x86_64.sh
```

There *IS* a version that is native to the new Apple Silicon processors, but on last investigation, many packages were missing and there were other configuration issues. If you want to try it out, go ahead. Just be aware that the x86_64 version works fine for now, and you may need to remove the ARM64 version and install the other one. 

Make sure you initialize your conda installation at the end.

```
. ~/.bashrc # reload your bashrc to make conda work
. ~/.bash_profile
conda install mamba # install mamba for faster installation
mamba activate
# finally, install packages
mamba install snakemake ipython ipdb jupyterlab biopython visidata miller flippyr mamba
```

You can also optionally use anaconda to control your R installation.

To do that, you can either install in your current standard env (`mamba install`) or make an R specific env (`mamba create -n R4.1`)

```
mamba install r-base=4.1 r-essentials
```

## SSH

### Minerva

Regenerate your SSH key for privacy and security. This will allow you to log into remote SSH servers including Github. See [the SSH section for all computers](#SSH-all) for more info.

<a name='SSH-all'>

First, generate or regenerate ssh keys. Check to see if `~/.ssh/id_rsa.pub` exists. If it exists on Minerva, delete `~/.ssh/id_rsa.pub` and `~/.ssh/id_rsa`, then create a new RSA key by running the following and hitting enter at all the prompts:

```
rm ~/.ssh/id_rsa*
ssh-keygen -t rsa -b 4096
```

If the files already exist on your laptop, you likely do not want to recreate them, so leave them be. If they don't exist, just run the creation step:

```
ssh-keygen -t rsa -b 4096
```

Finally, make an Elliptic Curve key for maximum security and ease of copying. This isn't accepted by all servers, but should be used where possible. Hit enter at all the prompts:

```
ssh-keygen -t ed25519 -a 100
```

More info can be found [here.](https://medium.com/risan/upgrade-your-ssh-key-to-ed25519-c6e8d60d3c54)

### Local config file

First, make sure the hidden `.ssh` directory exists in your home directory. You can make it by running `mkdir -p ~/.ssh`

Add the following to `~/.ssh/config` (if the file doesn't exist, make it):

```
Host minerva
   HostName minerva12.hpc.mssm.edu
   User [your username]
   ForwardX11Trusted yes
Host *
   ControlPath ~/.ssh/cm_socket/%r@%h:%p
   ControlMaster auto
   ControlPersist 1m
   Compression yes
   ServerAliveInterval 240
   ServerAliveCountMax 2
```

Then run `mkdir ~/.ssh/cm_socket`.
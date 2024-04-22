## SSHFS configuration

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

# Manual Configuration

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
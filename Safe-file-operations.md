This document contains best-practices for keeping your files safe and secure.

# Backup

**_Minerva does NOT back up project, work or scratch directories!_** [Home directories](https://labs.icahn.mssm.edu/minervalab/documentation/directories/home-directories/) are backed up to tape regularly.

The best way to back up your projects is to track them with `git` and Github. You can also make sure not to have unnecessary write permissions, and you can periodically archive important data.

## Git tracking

You should initialize your git repo when you start working on a project, and commit/push whenever you make major changes. You can do everything from the command line, or you can do some tasks online.

### Setup:

Install the latest [`git`](https://git-scm.com/) and [`gh`](https://cli.github.com/) using `mamba`:

```bash
mamba install -c conda-forge git gh
```

Then run the following to log in:

```
gh auth login
```

When it prompts you, select SSH rather than HTTPS.

### Initializing a project:

You can initialize a project on github.com by clicking the plus sign on the upper right, or you can use `gh`:

```
gh repo create marcoralab/my-project --private --template=marcoralab/template_dataset --description "describe your project here"
gh repo clone marcoralab/my-project
```

There is a `--clone` option when creating a repo, but it currently only works with your personal Github repos, so we recommend using the two steps above.

If that's hard to remember, you can put the following in your `.bashrc`

```bash
createproj(){
  gh repo create --private --template=marcoralab/template_dataset marcoralab/$@
  gh repo clone marcoralab/$1
}
```

You can also [set aliases](https://cli.github.com/manual/gh_alias_set) through the `gh` command.

Then, you can just run the following to make a new project:

```bash
createproj my-project --description "describe your project here"
```

### Committing and pushing changes:

When you have made changes to your project, do the following.

First, see what you have changed. This will show what files have changed:

```bash
git status
```

And this will show the exact changes:

```bash
git diff
```

Decide which files you want in the commit and run the following:

```bash
git add file1 file2 filen
```

Then commit your changes with a **_descriptive_** but short message:

```bash
git commit -m "this is exactly what I did"
```

If you need a longer description, you can put a second `-m` after the first one.

Finally, push your changes to the Github repository:

```bash
git push
```

### Pulling changes:

If you make changes online, in a different folder, or on a different computer, you can pull the changes using the following command:

```bash
git pull
```

### Deleting files

Do not delete files in a git repo using your file manager or using the `rm` command. This will cause problems with deleting the files upstream. Instead do the following:

```bash
git rm file1 file2
git commit -m "removed deprecated files"
git push
```

If you screw up and delete the files locally, it's not the end of the world. Just run this:

```bash
git rm $(git ls-files --deleted)
git commit -m "removed deprecated files"
git push
```

### Cloning remote repos:

If you want to download a remote repo from github, it is simplest with github cli:

```bash
gh repo clone OWNER/REPO
```

This is short for `git clone git@github.com:OWNER/REPO.git` (prefered) or `git clone https://github.com/OWNER/REPO.git`, which can still be used.

## Archiving

Minerva has a tape backup and archiving system. We do NOT recommend using the backup capability because files are only retained for 90 days, but archiving is useful to back up large files and results:

Due to usability and lab management issues with directly archiving, please use the script we have generated.

* Checks that you are using screen or tmux
* Make a tarball (uses scratch to avoid taking extra space)
* Indexes all files in the directory
* Keep small useful files like logs, outputs, images, scripts and config files
* Deletes files if requested
* Archives files
* Leaves a list of deleted files in the directory
* Makes a central database of archived files for the lab

It can be found here: https://github.com/BEFH/archiving

Documentation is not yet written for the archiving script, and there may be issues with archiving extremely large directories (> 1 TiB), but this will be developed further shortly.

# Copying and moving files

## Symbolic linking:

If you want to use the same files in multiple places, use symlinks to have them appear elsewhere without taking up more space.

```bash
ln -rs source destination
```

When you list directory contents with `ls -l`, you can see where the links point to.

There are a few caveats:

* If the original files move, the links will break and need to be recreated.
* If you modify the contents of the symlinks, the original files will be changed. Make sure to set the original files to read only with `chmod -w filename` if you want them to be read-only.
* The links are relative to the directory they're in.
  * Either create them in their directory or use the `-r` switch.
  * To move them, run `ln -sr "$(readlink "$i")" newdir/"$i"`

## Copying and moving

If you are moving or copying across file systems, use `rsync` with checksumming. Your Minerva home directory is on a different file system than your work and project directories. Your scratch directory is also on a different file system than any of the others. We do not recommend using `cp` or `mv` except within git-tracked directories.

### On Minerva using `rsync`

_If you are copying the contents of a directory, append a slash after the source. If you are copying a file or want the source directory to go inside the destination, do not use a slash._

Rsync will only copy files and directories that are not in the destination or that are different from those at the destination.

To use rsync within Minerva, use the following command:

```bash
rsync -vca source/ destination
```

This means keep the user, group, permissions, and times, as well as recreating symlinks and devices. It will also copy recursively, print what it's doing and check file integrity with checksums.

If you do not want to preserve the user and group, do the following:

```bash
rsync -vcrtpl source/ destination
```

Omit `-p` to drop permissions, and omit `-l` to not recreate links.

If you want to move rather than copying, delete the original files/folders after successfully copying them.

### Remote copies using rsync

Rsync can also be used to copy files to and from your laptop, but should only be used for small transfers:

```
rsync -vcrt source/ minerva:destination
```

to upload or the following to download:

```
rsync -vcrt minerva:source/ destination
```

These will work if you have Minerva as `minerva` in your `.ssh/config`. Otherwise, it will look like this:

```
rsync -vcrt username@minerva.hpc.mssm.edu:source destination
```

**_Do not download any PHI!_**

### Remote copies using globus

For large transfers, Mount Sinai wants us to use Globus.

Go [here](https://app.globus.org/) in your browser and log in with your Sinai account. (select "Icahn School of Medicine at Mount Sinai" and click "Continue")

Then, in the file manager, click "Collections", search for Arion and click "MSSM Minerva Arion Filesystem" to access `/sc/arion`.

You will need to install [Globus Connect Personal](https://www.globus.org/globus-connect-personal) on your computer to access it and transfer files.

# Removing files

Do not use `rm -rf` unless you know what you are doing and triple-check the command.

# Permissions

All files should be readable only by you and the group. If the files are limited access, they should only be readable by you, and you can use linux ACLs to grant permission to certain users or groups.

For setting basic permissions, use `chmod`. A tutorial is [here](https://www.howtoforge.com/tutorial/linux-chmod-command/).

For ACLs use `setfacl` and `getfacl`. A tutorial is [here](https://www.redhat.com/sysadmin/linux-access-control-lists).

To view permissions and ACLs on a file or directory:

```
getfacl file
```

To set ACLs for a single file to `rwx` for `user` and `rx` for user2:

```
setfacl -m u:user:rwx,u:user2:r-x,m::rwx file
```

Setting the permission mask with `m::rwx` ensures that everyone gets the exact permissions you specify.

To set recursive permissions on a directory:

```
setfacl -Rm u:user:rwx,u:user2:r-x,m::rwx directory
```

And to set default permissions:

```
setfacl -Rdm u:user:rwx,u:user2:r-x,m::rwx directory
```

You will need to set ACLs and default ACLs separately.
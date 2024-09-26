We use [Anaconda](https://anaconda.org/) and [Mamba](https://mamba.readthedocs.io/en/latest/) to manage packages in the lab. You should already have an environment set up after running the setup script.

# Packages

You can use `mamba` to install packages that are not provided on your computer or on Minerva, and you can also override the versions that are already on the computer/server. You can install various command line tools, python packages, R packages, and more.

## Getting the package name

If you think you know the package name you can confirm with `mamba repoquery search r-dplyr`, for example, but this will not work with partial package names. For example, `mamba repoquery search dplyr` won't work. If you're not sure of the full name, search on [anaconda.org](https://anaconda.org/) or use wildcards like `mamba repoquery search '*dplyr'`.

Sometimes, the command you're looking for is not actually the package name. You can google the command or script name to try and find the package name in that case.

See the "R packages" section for R package names.

## Installing packages

To install one or more packages, run the following command:

```
mamba install [package_one[=version]] [package_2] [package_n]
```

You can provide a package version or not for any of the packages in the environment, and you can install any number of packages at the same time.

## R packages

R packages are available in the `conda-forge` anaconda repo. **Please *do not* use `install.packages()` or `BiocManager::install()` unless mamba fails.** Also, do not use `devtools::install_github("author/package")` or `devtools::install_github("author/package")` in your main environment. If you need to use any of those commands, make a separate conda environment for that analysis.

### Installing CRAN packages

If you would normally install a package with `install.packages()`, it is a CRAN package, and will be on anaconda as `r-[package name in lower case]`. For example, `dplyr` is `r-dplyr`.

### Installing Bioconductor packages

If you would normally install a package with `BiocManager::install()`, it is a Bioconductor package, and will be on anaconda as `bioconductor-[package name in lower case]`. For example, `GENESIS` is `bioconductor-genesis`.

### Pinning R version

Mamba and Condo will try to install the latest version of any packages requested. That means that it will usually try to update the R version if a new version is available. Because of this, always add `r-base=[VERSION] to your list of packages to install. If not, always confirm that the R version is not accidentally changing. The overall installation command might look like this:

```bash
mamba install r-base=4.2 bioconductor-genesis r-ggrepel
```

### Make sure you are in the correct environment

Anaconda and Mamba are designed to easily create different environments for different analyses. If you open a new terminal to install packages, even within RStudio, please make sure you are in the correct environment before installing your R packages.

# Environments

Sometimes packages don't get along or you need to do something that may interfere with your normal packages. To deal with these situations you can have separate environments with different packages for different projects and scripts. You can also build environments for different parts of pipelines and export them for reproducibility.

## To create a new environment

### From scratch

```
mamba create -n [env name] [package_1=version] [package_2] [package_n]
```

You can provide a package version or not for any of the packages in the environment, just like with `mamba install`. 

### From an environment yaml file

You can install an environment from a snakemake pipeline or from an exported environment using the following command:

```
mamba env create -f [environment.yaml]
```

Make sure the environment yaml [has the environment name on the first line.](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#create-env-file-manually)

## Activating and deactivating environments

To use an environment, just run `conda activate [env_name]`. Then, the environment name should be visible on your command prompt.

To stop using the environment, run `conda deactivate`.

## Exporting environments

To export an environment for Snakemake or to recreate the environment, activate the environment and run the following:

`mamba env export > some_file.yml`

If you are making an environment for Snakemake, make sure that there are no packages that are unnecessary for the pipeline. In other words, don't use your main environment.

## Other operations

There is a good help page [here](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html). Just replace `conda` with `mamba` before running commands.

## Troubleshooting environments

### Recreating an environment

1.  Make sure the environment is activated

```
conda activate [env_name]
```

2.  Export environment

```
mamba env export > recreate.yml
```

3.  Delete environment

```
mamba env remove --name [env_name]
```

4.  Recreate environment

```
mamba env create -f recreate.yaml
```

5.  If that fails, remove any lines from the recreate.yaml that could not be solved for

### bioconductor-genomeinfodbdata

If `bioconductor-genomeinfodbdata` is giving you trouble, just remove it.

```
mamba remove -y bioconductor-genomeinfodbdata
```

This will cause the removal of rtracklayer and biomaRt, which can be reinstalled later.
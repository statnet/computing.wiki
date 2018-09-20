This page describes the steps needed on Hyak to build the latest version of R with a up-to-date GCC compiler. 

### 1. Work on the build node. 

For Hyak, run:
```bash
srun -p build --time=6:00:00 --mem=100G --pty /bin/bash
```

For Mox, run:
```bash
srun -p build --time=6:00:00 --mem=40G --pty /bin/bash
```

These are good functions to set up aliases for. (TODO: Link to alias page)

### 2. Clone Spack (https://spack.readthedocs.io/en/latest/#)

Move to the folder you'd like to store everything (this can be your personal home directory), then clone spack.
```bash
git clone https://github.com/spack/spack.git
```

After cloning, load Spack functions and variables into the environment:

```bash
. spack/share/spack/setup-env.sh
```

### 3. Tell Spack about Your Existing Compilers

Spack needs to know what to compile new packages with. This will find them and store them in a configuration file.
```bash
spack compiler find
```

If you are having any challenges with compiling GCC, below, you have have a previous version of this compiler configuration file. In this case, just clear that all out and restart with the following. Note, replace `sjenness` with your Hyak user name.

```bash
rm -r -f /usr/lusers/sjenness/.spack
spack compiler find
```

### 4. Install GCC

Install the spack gcc package. This takes a while, around 2.5 hours, so just let it run.

```bash
spack install -j1 gcc 
```

### 5. Reload Spack Environment

Reload the Spack environment to identify the new GCC module that you have built, then load that module. The actual module name will look like `module load gcc-8.2.0-gcc-4.8.5-rhsxipz` but with different letters at the end; use tab after 8 to look it up with autocomplete.

```bash
. spack/share/spack/setup-env.sh
module load gcc-8[Tab to auto-complete]
```

Tell Spack to add this new compiler to the list with:
```bash
spack compiler find
```

### 6. Build R

This will build the latest version of R with the new GCC (if you have another version of GCC, sub in that version for 8.2.0.

```bash
spack install -j1 r %gcc@8.2.0
```
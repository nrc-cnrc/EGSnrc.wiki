Strictly speaking, EGSnrc is not a software, but a software *toolkit*: a
collection of source code files that must be compiled in order to create a
working software that models the passage of ionizing radiation in materials.
EGSnrc is free software, the whole point of which is to provide users with the
freedom to inspect the code and, perhaps more importantly, modify it to suit
their specific needs. Distributing the software as source code meets these free
software objectives, but it makes upgrading a little more complicated, because the newer files must in
turn be compiled to build the upgraded software.

## EGSnrc structure

It is important to know a little bit about the EGSnrc file structure in order
to understand how it can be upgraded. When you clone EGSnrc with `git` or
download it (and uncompress the `.zip` or `.tar` archive), you obtain the
following top-level directory:

```
EGSnrc/
    HEN_HOUSE/
    LICENCE
    LICENCE.md
    README.md
```

Once EGSnrc is configured, following the installation instructions, a personal
user area `egs_home` is normally added:

```
EGSnrc/
    HEN_HOUSE/
    LICENCE
    LICENCE.md
    README.md
    egs_home/
```

Note that you can rename the `EGSnrc` directory as you please, and pick another
name for `egs_home` during the configuration step. *However, in
this document, we use these default names.*

The `HEN_HOUSE/` contains all the EGSnrc files required to build the software,
whereas the `egs_home` area is your own work area, where you can modify
applications or create new ones. EGSnrc comes with a few ready-made applications (for example DOSXYZnrc,
egs_chamber, etc.) which are initially copied from `HEN_HOUSE/user_codes/` to
`egs_home` during the configuration step. Under normal circumstances, an EGSnrc application reads inputs and
output simulation results under its own directory under `egs_home/`. For example, the input and output files for the `egs_chamber` application would be located in the `egs_home/egs_chamber/` directory.


## Upgrading a standalone installation

If EGSnrc was installed from a standalone archive (downloaded `.zip` or `.tar` file), then
the only general recommendation we can provide to upgrade the software reliably is to:

1. Move your existing `EGSnrc` directory to a backup location (or simply rename it);
2. Download and configure the new version as per the installation instructions;
3. Carefully migrate your `egs_home/` user files (for example simulation inputs) from the backup location.

## Upgrading a git installation

If EGSnrc is installed via the `git clone` command (recommended), it is also possible to upgrade by moving the existing `EGSnrc` directory, cloning a fresh copy, confiure and migrate `egs_home` files. However, it is best in this case to leverage the `git` software to manage and automate the process somewhat.

### Installing EGSnrc for easy upgrade






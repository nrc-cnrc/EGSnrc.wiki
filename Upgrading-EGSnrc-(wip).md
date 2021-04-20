Strictly speaking, EGSnrc is not a software, but a software *toolkit*: a
collection of source code files that must be compiled in order to create a
working software that models the passage of ionizing radiation in materials.
EGSnrc is free software, the whole point of which is to provide users with the
freedom to inspect the code and, perhaps more importantly, modify it to suit
their specific needs. Distributing the software as source code meets these free
software objectives, but it makes upgrading a little more complicated, because
the newer files must in turn be compiled to build the upgraded software.

## EGSnrc structure

It is useful to know a little bit about the EGSnrc file structure in order to
better understand the upgrade process. When you
[clone EGSnrc](https://github.com/nrc-cnrc/EGSnrc/wiki/install-EGSnrc-on-linux#option-1-clone-the-git-repository-strongly-recommended)
with `git` or
[download it ](https://github.com/nrc-cnrc/EGSnrc/wiki/install-EGSnrc-on-linux#option-2-download-a-zipped-archive)
(and uncompress the `.zip` or `.tar` archive), you obtain the following
top-level directory:

```
EGSnrc/
    HEN_HOUSE/
    LICENCE
    LICENCE.md
    README.md
```

Once the [EGSnrc configuration](https://github.com/nrc-cnrc/EGSnrc/wiki/install-EGSnrc-on-linux#3-configure-egsnrc) is complete, a personal
user area `egs_home` is added:

```
EGSnrc/
    HEN_HOUSE/
    LICENCE
    LICENCE.md
    README.md
    egs_home/
```

Note that you can rename the `EGSnrc` directory as you please, and pick another
name for `egs_home` during the configuration step. *However, in this document,
we use these default names.*

The `HEN_HOUSE/` directory contains all the EGSnrc files required to build the
software, whereas the `egs_home` area is your own work area, where you can
modify applications or create new ones. EGSnrc comes with a few ready-made
applications (for example DOSXYZnrc, egs_chamber, etc.) which are initially
copied from `HEN_HOUSE/user_codes/` to `egs_home` during the configuration step
(hence after configuration, changes under`HEN_HOUSE/user_codes` have no effect
unless the configuration is run again). Under normal circumstances, an EGSnrc
application reads inputs and writes simulation outputs under its own directory
under `egs_home/`. For example, the input and output files for the
`egs_chamber` application would be located in the `egs_home/egs_chamber/`
directory. , since these applications are compiled and run from `egs_home`.

## Upgrading a standalone installation

If EGSnrc was installed from a standalone archive (downloaded `.zip` or `.tar`
file), then the only general recommendation we can provide to upgrade the
software reliably is to:

1. Move your existing `EGSnrc` directory to a backup location (or simply rename it);
2. Download and configure the new version as per the installation instructions;
3. Carefully migrate your `egs_home/` user files (for example simulation inputs) from the backup location.

The command `diff -r` might prove useful to list all changes between your old
and new directories, to ensure you migrate all local modifications
to your upgraded installation.

## Upgrading a git installation

If EGSnrc is installed via the `git clone` command (recommended), it is also
possible to upgrade by moving the existing `EGSnrc` directory, etc., as
mentioned above. However, it is much more convenient to leverage the `git`
version control software to manage and automate the process: *that's what it's
for!*

### Install EGSnrc for easy upgrades

If you are very familiar with EGSnrc and `git`, the procedure can be
summarized as follows:

1. Clone the repository
2. Checkout a new branch (e.g., `myegsnrc`) to record the local configuration
3. Configure EGSnrc as usual, but *do not compile any user application*
4. Commit the configuration on the `myegsnrc` branch
5. Compile the user applications in `egs_home/`
6. Checkout a new branch (e.g., `mychanges`) to record your local modifications
7. Modify the code to suit your purposes
8. Commit changes on the `mychanges` branch
9. Recompile modified applications (and reconfigure EGSnrc if needed)
10. Repeat steps 7 to 9 as needed for additional code modifications

Otherwise, below we provide the detailed steps we follow to install EGSnrc and
record local code modifications git `git`, to make it easy to upgrade to a
future release. It is a little more work up front, but it pays off with a
smooth upgrade path later on.

#### 1. Clone the repository

We first clone the EGSnrc repository and go inside the newly created directory
(don't type the `>` symbol, it is only meant to indicate commands that should
be entered in the terminal):

```bash
> git clone git@github.com:nrc-cnrc/EGSnrc.git
> cd EGSnrc/
```

We are now on the `master` branch of the repository, which is the most stable
version of the software, and is updated about once a year with every new
release:

```bash
> git branch
* master
```

Visually, a git branch is often represented as the **label** of a node in a
tree of *commits*, where a commit is a shrink-wrapped change in the software
(be it new files, file deletions, changes to files, or all of these at the same
time). For example, let's visualize the `master` branch tip as a node:

![main branch](images/egs-upgrade-01.png)

(It is possible to see this node graph in text format in the terminal with the
`git log --graph` command).

If we wanted to work off the `develop` branch instead (which is regularly
updated between official releases and is considered *unstable*), we could issue
the command `git checkout develop` at this point to move to that branch (or any
other version for that matter). *Note that for published work we strongly
recommend using an official release on the `master` branch.*

#### 2. Create a local branch

We now create a new branch, let's call it `myegsnrc`, to preserve our local
configuration, and move to that branch:

```bash
> git branch myegsnrc           # create new branch (pick any name)
> git checkout myegsnrc         # move to the newly created branch
Switched to branch 'myegsnrc'
```

At this point, the two branches `master` and `myegsnrc` point to the exact same
`commit` (the same node in the graph). Any number of branch labels can be
attached to the same commit.

Here the commit hash `a6fc389c6465c949645380976f38a013a639759c` (commonly
abbreviated to its first 7 characters) is the unique signature of the EGSnrc
software at this stage of development. The rest of the `git log` output shows
the chain of commits going back to the first commit `4534cdd` in 2012 (when
EGSnrc was migrated to git).

#### 3. Configure EGSnrc

We configure the software as usual, except:

1. for the configuration name we pick the first 7 characters of the current commit hash shown in git log (here `a6fc389`);
2. **we do not
compile any user application** at this time: when asked `You may
now compile user codes. Please select:`, we choose the option `3 none (default)`
to avoid the source code copied into `egs_home`.

However, we update our shell resource file (`.bashrc` for example) as instructed at the end of the configuration. Once the configuration is
completed, `git status` shows what files have been added in the top-level `EGSnrc`
directory during this configuration step:

```bash
> git status --ignored
On branch myegsnrc
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	HEN_HOUSE/specs/a6fc389.conf
	HEN_HOUSE/specs/dosxyznrc_a6fc389.spec
	HEN_HOUSE/specs/egspp_a6fc389.conf

Ignored files:
  (use "git add -f <file>..." to include in what will be committed)
	HEN_HOUSE/bin/
	HEN_HOUSE/egs++/dso/
	HEN_HOUSE/lib/
	HEN_HOUSE/log/
	HEN_HOUSE/mortran3/mornew77.lst
	HEN_HOUSE/omega/beamnrc/tools/beam_build.lst
	HEN_HOUSE/omega/beamnrc/tools/beam_build_a6fc389.f
	HEN_HOUSE/omega/beamnrc/tools/mortjob.mortran
	HEN_HOUSE/omega/progs/addphsp/addphsp_a6fc389.f
	HEN_HOUSE/omega/progs/addphsp/addphsp_a6fc389.mortlst
	HEN_HOUSE/omega/progs/addphsp/mortjob.mortran
	HEN_HOUSE/omega/progs/beamdp/beamdp_a6fc389.f
	HEN_HOUSE/omega/progs/beamdp/beamdp_a6fc389.mortlst
	HEN_HOUSE/omega/progs/beamdp/mortjob.mortran
	HEN_HOUSE/omega/progs/ctcreate/ReadCT_DICOM.o
	HEN_HOUSE/omega/progs/ctcreate/ctcreate_a6fc389.F
	HEN_HOUSE/omega/progs/ctcreate/ctcreate_a6fc389.mortlst
	HEN_HOUSE/omega/progs/ctcreate/mortjob.mortran
	HEN_HOUSE/omega/progs/readphsp/mortjob.mortran
	HEN_HOUSE/omega/progs/readphsp/readphsp_a6fc389.f
	HEN_HOUSE/omega/progs/readphsp/readphsp_a6fc389.mortlst
	HEN_HOUSE/omega/progs/statdose/mortjob.mortran
	HEN_HOUSE/omega/progs/statdose/statdose_a6fc389.f
	HEN_HOUSE/omega/progs/statdose/statdose_a6fc389.mortlst
	HEN_HOUSE/pegs4/mortjob.mortran
	HEN_HOUSE/pegs4/pegs4_a6fc389.f
	HEN_HOUSE/pegs4/pegs4_a6fc389.mortlst
	egs_home/

nothing added to commit but untracked files present (use "git add" to track)
```

The `--ignored` option here instructs git to list even the files it has been
told to ignore for version control (in the `EGSnrc/.gitignore` file). We see
that there are 3 untracked files which contain configuration information and,
beyond a bunch of intermediate source code and object files created during the
compilation, that the entire `egs_home` directory is also ignored by git.

#### 4. Commit the configuration

What we want is to keep track of these newly created configuration file and
application source code files under `egs_home/`. Hence we tell git to `add`
those to the repository (on the `myegsnrc` branch):

```bash
> git add HEN_HOUSE/specs/
> git add --force egs_home/
```

The `--force` option here tells git to add the `egs_home/` directory even if it
is normally ignored. Next, we `commit` our change with a message to log the
purpose of this change:

```bash
> git commit -m "Add local configuration and egs_home"
```

At this point we have a clean working directory for a configured version of
EGSnrc:

```bash
> git status
On branch myegsnrc
nothing to commit, working tree clean
```

The branches now look like the figure below: the `myegsnrc` branch is ahead of
`master` by the one commit we just added (the `FT` on the node here are just
the initials of the persone who created the commit).

![](images/egs-upgrade-02.png)

The `myegsnrc` branch points to our pristine, freshly configured EGSnrc. From
now on git will be able to track any change between the files on disk and this
pristine state, including changes to application source code under `egs_home/`.

#### 5. Compile user applications

Since we have not compiled any EGSnrc application in `egs_home/` during the
configuration, we must compile it now by entering the application directory,
and issuing the `make` command. For example, for the `egs_chamber` application:

```bash
> cd egs_home/egs_chamber/
> make
(...)
```

Note that we don't have to compile every application. We compile only the
one(s) we need, and compile additional ones later on as needed. Even after
compiling applications, `git status` still reports a clean state because git
ignores the intermediate source code and object files, as well as the compiled
binaries (but we can nevertheless list them with `git status --ignored`).

#### 6. Create a branch to track local modifications

In order to upgrade EGSnrc smoothly while preserving our local modifications,
we must `commit` our changes. To this end, we create a new branch, say
`mychanges`, and move to this new branch:

```bash
> git branch mychanges
> git checkout mychanges
Switched to branch 'mychanges'
```

#### 7. Modify the code as needed

For the sake of illustration, suppose we now modify the core source code file
`HEN_HOUSE/src/egsnrc.mortran`, and the source code of applications `dosxyznrc`
and `egs_chamber` under `egs_home/`. Then, `git status` lists the modified
files:

```bash
> git status
On branch mychanges
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   HEN_HOUSE/src/egsnrc.mortran
	modified:   egs_home/dosxyznrc/dosxyznrc_user_macros.mortran
	modified:   egs_home/egs_chamber/egs_chamber.cpp

no changes added to commit (use "git add" and/or "git commit -a")
```

#### 8. Commit local modifications

We commit our local source code changes on the current branch `mychanges` with
the following commands:

```bash
> git add -u                                            # add all updated files to the next commit
> git commit -m "Modify EGSnrc code for my purposes"    # record the changes in the repository (with given message)
```

The tree of commits now looks like this: the `mychanges` branch is ahead of
`myegsnrc` by the one commit we added to record our local modifications.

![mychanges branch](images/egs-upgrade-03.png)

#### 9. Recompile user applications

Recall that for such change to take effect in any EGSnrc application, we must
recompile it by entering the application directory inside `egs_home/` and
issuing the `make` command. Note also that changes to a few files within EGSnrc
may require to run the configuration again to take effect.

#### 10. Repeat as needed for additional modifications

We can continue to commit additional modifications as we go. In fact it is
preferable to create many small commits, by using `git add -u` and `git commit`
often, so that each commit relates to a single change, conceptually (though
possibly involving many files). For example, after a few more local
modifications the tree of commits could look something like this:

![more commits on mychanges branch](images/egs-upgrade-04.png)

### Checking what has changed

After configuring EGSnrc and adding local files and modifications to a new
branch, as described above, git can provide a detailed account of all
modifications compared to our pristine reference preserved on the `myegsnrc`
branch:

```bash
> git log --stat myegsnrc..mychanges

commit ed6a77dd2d7692cc2e4ba720633d1a0c7bd6fe1c (HEAD -> mychanges)
Author: Frederic Tessier
Date:   Mon Apr 19 18:07:07 2021 -0400

    Modify EGSnrc code for my purposes

 HEN_HOUSE/src/egsnrc.mortran                     | 2 ++
 egs_home/dosxyznrc/dosxyznrc_user_macros.mortran | 8 ++++----
 egs_home/egs_chamber/egs_chamber.cpp             | 2 +-
 3 files changed, 7 insertions(+), 5 deletions(-)
```

To further see what the changes are in all files, in detail, we use the `git diff` command:

```diff
> git diff myegsnrc..mychanges

diff --git a/HEN_HOUSE/src/egsnrc.mortran b/HEN_HOUSE/src/egsnrc.mortran
index fd81573..ef8cc09 100644
--- a/HEN_HOUSE/src/egsnrc.mortran
+++ b/HEN_HOUSE/src/egsnrc.mortran
@@ -993,6 +993,8 @@ SUBROUTINE ELECTR(IRCODE);
 "                                     for low energy transport     "
 "******************************************************************"

+"This is my favourite subroutine"
+
 $IMPLICIT-NONE;

 $INTEGER IRCODE;
diff --git a/egs_home/dosxyznrc/dosxyznrc_user_macros.mortran b/egs_home/dosxyznrc/dosxyznrc_user_macros.mortran
index 395d966..974ae31 100644
--- a/egs_home/dosxyznrc/dosxyznrc_user_macros.mortran
+++ b/egs_home/dosxyznrc/dosxyznrc_user_macros.mortran
@@ -87,11 +87,11 @@
 "
 REPLACE {$STAT}    WITH {10}  "Number of batches to use in calcn of statistics"
                               "It works with $STAT = 1 but gives no stats"
-REPLACE {$MXMED}   WITH {20}   "Maximum number of media
+REPLACE {$MXMED}   WITH {50}   "Maximum number of media
 REPLACE {$MXSTACK} WITH {900000}  "Maximum particle stack size
-REPLACE {$IMAX}    WITH {128} "Maximum number of x cells
-REPLACE {$JMAX}    WITH {128} "Maximum number of y cells
-REPLACE {$KMAX}    WITH {128} "Maximum number of z cells
+REPLACE {$IMAX}    WITH {256} "Maximum number of x cells
+REPLACE {$JMAX}    WITH {256} "Maximum number of y cells
+REPLACE {$KMAX}    WITH {512} "Maximum number of z cells
 REPLACE {$MAXDOSE} WITH {{COMPUTE $IMAX*$JMAX*$KMAX+1}}
          "Number of dose regions, can be set to < $IMAX*$JMAX*$KMAX if "
          "necessary to reduce memory requirement, +1 for outside region"
diff --git a/egs_home/egs_chamber/egs_chamber.cpp b/egs_home/egs_chamber/egs_chamber.cpp
index 25cd55f..929242f 100644
--- a/egs_home/egs_chamber/egs_chamber.cpp
+++ b/egs_home/egs_chamber/egs_chamber.cpp
@@ -2628,7 +2628,7 @@ void EGS_ChamberApplication::outputResults() {
     for(int j=0; j<ngeom; j++) {
         double r,dr; dose->currentResult(j,r,dr);
         if( r > 0 ) dr = 100*dr/r; else dr = 100;
-        EGS_Float norm = 1.602e-10*current_case/source->getFluence();
+        EGS_Float norm = 1.60217662e-10*current_case/source->getFluence();
         norm /= mass[j];
        //*HB_start************************
         if(pu_flag&&j) {
```

When [citing EGSnrc](https://github.com/nrc-cnrc/EGSnrc/wiki/Citing-EGSnrc) for
published simulation work, such local modifications
[should be reported](https://github.com/nrc-cnrc/EGSnrc/wiki/Citing-EGSnrc#citing-egsnrc-with-code-modifications)
to allow anyone to rebuild the state of the software used for the publication.

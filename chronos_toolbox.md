## chronos-toolbox.py

Build Chronos RPM and DEB packages from sources.

### build

To build an arbitrary tagged version:

    $ chronos-toolbox.py build --chronos-version 2.4.0

To build from master branch:

    $ chronos-toolbox.py build --chronos-version master

To build from arbitrary commit sha:

    $ SHA=...
    $ chronos-toolbox.py build --chronos-master-branch $SHA --chronos-version $SHA

To use an alternative repository:

    $ chronos-toolbox.py build --chronos-version 2.4.0 --chronos-git-repository https://github.com/<username>/chronos-fork.git

### show-releases

This command is going to list available tags for a given repository.

    $ chronos-toolbox.py show-releases
    INFO:chronos-toolbox.py:Updating sources for https://github.com/mesos/chronos.git...
    INFO:chronos-toolbox.py:Done.
    INFO:chronos-toolbox.py:Releases:
    1.0.0
    2.0.1
    2.1.0
    2.3.2
    2.3.3
    2.3.4
    2.4.0
    2.4.0-RC1
    2.4.0_mesos-0.24
    master

To use an alternative repository:

    $ chronos-toolbox.py show-releases --chronos-git-repository https://github.com/<username>/chronos-fork.git
    INFO:chronos-toolbox.py:Updating sources for https://github.com/mesos/chronos.git...
    INFO:chronos-toolbox.py:Done.
    INFO:chronos-toolbox.py:Releases:
    1.0.0
    2.0.1
    2.1.0
    2.3.2
    2.3.3
    2.3.4
    2.4.0
    2.4.0-RC1
    2.4.0_mesos-0.24
    master

### show-builds

List local builds:

    $ chronos-toolbox.py show-builds
    2.4.0

### show-sources

List locally stored Marathon sources with origins:

    $ chronos-toolbox.py show-sources
    https://github.com/mesos/chronos.git in directory /Users/rad/.mesos-toolbox/chronos/sources/chronos/5176228f7b622c1b10c56c9992945210

### remove-build

Remove local build.

    $ chronos-toolbox.py remove-build --chronos-version 2.4.0
    You are about to remove Chronos build for 2.4.0.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### remove-sources

Remove locally stored Marathon sources for a given `--chronos-git-repository` repository:

    $ chronos-toolbox.py remove-sources
    You are about to remove Chronos sources for https://github.com/mesos/chrons.git.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### check-this-system

Helper command. Check if all software required for this tool to work is installed.

    $ chronos-toolbox.py check-this-system
    INFO:chronos-toolbox.py:Checking dependencies:
    INFO:chronos-toolbox.py: -> Docker?             : Yes
    INFO:chronos-toolbox.py: -> Git?                : Yes

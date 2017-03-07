## marathon-toolbox.py

Build Marathon RPM and DEB packages from sources.

### build

To build an arbitrary tagged version:

    $ marathon-toolbox.py build --marathon-version v0.15.3

To build from master branch:

    $ marathon-toolbox.py build --marathon-version master

To build from arbitrary commit sha:

    $ SHA=...
    $ marathon-toolbox.py build --marathon-master-branch $SHA --marathon-version $SHA

To use an alternative repository:

    $ marathon-toolbox.py build --marathon-version v0.15.2-RC1 --marathon-git-repository https://github.com/<username>/marathon-fork.git

### show-releases

This command is going to list available tags for a given repository.

    $ marathon-toolbox.py show-releases
    INFO:marathon-toolbox.py:Updating sources for https://github.com/mesosphere/marathon.git...
    INFO:marathon-toolbox.py:Done.
    INFO:marathon-toolbox.py:Releases:
    build-pr-1933
    marathon-0.0.2
    marathon-0.1.0
    marathon-0.1.1
    marathon-0.2.0
    marathon-0.2.1
    marathon-0.3.0
    marathon-0.4.0
    marathon-0.4.1
    marathon-0.5.0
    marathon-0.5.0_mesos-0.16.0
    marathon-0.5.1
    marathon-0.5.1_mesos-0.16.0
    marathon-0.6.0
    marathon-0.6.1
    marathon-0.9.1-4e89e3d7b1532a2251489fc8245d264681eb2f09
    origin
    v0.10.0
    v0.10.0-RC1
    v0.10.0-RC2
    v0.10.0-RC3
    v0.10.0-RC4
    v0.10.0-RC5
    v0.10.1
    v0.10.1-RC1
    ...

To use an alternative repository:

    $ marathon-toolbox.py show-releases --marathon-git-repository https://github.com/<username>/marathon-fork.git
    INFO:marathon-toolbox.py:Updating sources for https://github.com/<username>/marathon-fork.git...
    INFO:marathon-toolbox.py:Done.
    INFO:marathon-toolbox.py:Releases:
    build-pr-1933
    marathon-0.0.2
    marathon-0.1.0
    marathon-0.1.1
    marathon-0.2.0
    marathon-0.2.1
    ...

### show-builds

List local builds:

    $ marathon-toolbox.py show-builds
    v0.15.3

### show-sources

List locally stored Marathon sources with origins:

    $ marathon-toolbox.py show-sources
    https://github.com/mesosphere/marathon.git in directory /Users/rad/.mesos-toolbox/marathon/sources/marathon/262a3b341a940cbf89a434f4ba5caea1

### remove-build

Remove local build.

    $ marathon-toolbox.py remove-build --marathon-version v0.15.3
    You are about to remove Marathon build for v0.15.3.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### remove-sources

Remove locally stored Marathon sources for a given `--marathon-git-repository` repository:

    $ marathon-toolbox.py remove-sources
    You are about to remove Marathon sources for https://github.com/mesosphere/marathon.git.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### check-this-system

Helper command. Check if all software required for this tool to work is installed.

    $ marathon-toolbox.py check-this-system
    INFO:marathon-toolbox.py:Checking dependencies:
    INFO:marathon-toolbox.py: -> Docker?             : Yes
    INFO:marathon-toolbox.py: -> Git?                : Yes

## Command line options

Coming soon.
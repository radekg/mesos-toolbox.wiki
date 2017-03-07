## mesos-toolbox.py

Build Mesos from sources.

## Commands

### build

To build an arbitrary tagged version:

    $ mesos-toolbox.py build --mesos-version 0.27.2 --os ubuntu:precise

To build from master branch:

    $ mesos-toolbox.py build --mesos-version master --os ubuntu:precise

To build from arbitrary commit sha:
    
    $ SHA=...
    $ mesos-toolbox.py build --mesos-master-branch $SHA --mesos-version $SHA --os debian:jessie

To use an alternative repository:

    $ mesos-toolbox.py build --mesos-version 0.28.0-rc2 --os debian:jessie --mesos-git-repository https://github.com/<username>/mesos-fork.git

### docker

To be added.

### show-releases

This command is going to list available tags for a given repository.

    $ mesos-toolbox.py show-releases
    INFO:mesos-toolbox.py:Updating sources for https://github.com/apache/mesos.git...
    INFO:mesos-toolbox.py:Done.
    INFO:mesos-toolbox.py:Releases:
    0.10.0
    0.11.0
    ...

To use an alternative repository:

    $ mesos-toolbox.py show-releases --mesos-git-repository https://github.com/<username>/mesos-fork.git
    INFO:mesos-toolbox.py:Updating sources for https://github.com/<username>/mesos-fork.git...
    INFO:mesos-toolbox.py:Done.
    INFO:mesos-toolbox.py:Releases:
    0.10.0
    0.11.0
    ...

### show-builds

List local builds:

    $ mesos-toolbox.py show-builds
    0.27.2-debian-jessie
    0.27.2-ubuntu-trusty
    ...

### show-mesos-sources

List locally stored Mesos sources with origins:

    $ mesos-toolbox.py show-mesos-sources
    https://github.com/apache/mesos.git in directory /Users/rad/.mesos-toolbox/mesos/sources/mesos/57bb0c87985936a961aa1c2b948e73c5

### show-packaging-sources

List locally stored `mesos-deb-packaging` sources with origins:

    $ mesos-toolbox.py show-packaging-sources
    https://github.com/mesosphere/mesos-deb-packaging.git in directory /Users/rad/.mesos-toolbox/mesos/sources/mesos-packaging/0042f23930566981d5fa06ba040465a5

### remove-build

Remove local build.

    $ mesos-toolbox.py remove-build --mesos-version 0.27.2 --os ubuntu:precise
    You are about to remove Mesos build for 0.27.2 ubuntu:precise.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### remove-mesos-sources

Remove locally stored Mesos sources for a given `--mesos-git-repository` repository:

    $ mesos-toolbox.py remove-mesos-sources
    You are about to remove Mesos sources for https://github.com/apache/mesos.git.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### remove-packaging-sources

Remove locally stored `mesos-deb-packaging` sources for a given `--packaging-git-repository` repository:

    $ mesos-toolbox.py remove-packaging-sources
    You are about to remove mesos-deb-packaging sources for https://github.com/mesosphere/mesos-deb-packaging.git.
    Are you sure you want to proceed? (y or yes to continue): y
    $

### check-this-system

Helper command. Check if all software required for this tool to work is installed.

On OS X:

    $ mesos-toolbox.py check-this-system
    INFO:mesos-toolbox.py:Checking dependencies:
    INFO:mesos-toolbox.py: -> Docker?             : Yes
    INFO:mesos-toolbox.py: -> Git?                : Yes
    INFO:mesos-toolbox.py: -> Command line tools? : Yes
    INFO:mesos-toolbox.py: -> Java 8?             : Yes
    INFO:mesos-toolbox.py: -> Maven?              : Yes
    INFO:mesos-toolbox.py: -> Subversion 1.9.x?   : Yes
    INFO:mesos-toolbox.py: -> autoconf?           : Yes
    INFO:mesos-toolbox.py: -> automake?           : Yes
    INFO:mesos-toolbox.py: -> libtool?            : Yes
    INFO:mesos-toolbox.py: -> apr?                : Yes

On Linux:

    $ mesos-toolbox.py check-this-system
    INFO:mesos-toolbox.py:Checking dependencies:
    INFO:mesos-toolbox.py: -> Docker?             : Yes
    INFO:mesos-toolbox.py: -> Git?                : Yes

## Docker images

The toolbox comes with a bunch of Docker files for the Mesos build process. There is one Docker file per operating system. These files can be found in the `docker/mesos` folder.  
It is possible to use an alternative directory containing your own Docker file. To do so, use `--docker-templates` configuration option.  
The assumption is:

    $ DOCKER_TEMPLATES_DIR=/tmp/alternative-docker-templates
    $ ls -la $DOCKER_TEMPLATES_DIR/
    ...
    drwxr-xr-x  3 rad  staff  102 26 Mar 23:37 alpine:3.1
    ...
    $ ls -la $DOCKER_TEMPLATES_DIR/alpine\:3.1/
    total 8
    drwxr-xr-x  3 rad  staff  102 26 Mar 23:37 .
    drwxr-xr-x  7 rad  staff  238 26 Mar 23:36 ..
    -rw-r--r--  1 rad  staff  756 26 Mar 23:37 Dockerfile
    $ 

To build for the system shown above, the following command can be used:

    $ mesos-toolbox.py build --mesos-version master --os alpine:3.1

## The build failed, what do I do

OK, so the build has failed with the error message similar to this:
  
    $ mesos-toolbox.py build --mesos-version 0.27.2 --os fedora:23
    ...
    INFO:mesos-toolbox.py:Recording build process to /Users/rad/.mesos/temp/0.27.2-fedora-23.1459293623.log.
    ...
    ERROR:mesos-toolbox.py:Mesos build failed. Leaving build log and temp directories for inspection. mesos=/Users/rad/.mesos/temp/0.27.2-fedora-23; packaging=/Users/rad/.mesos/temp/0.27.2-fedora-23-packaging

The program has left the following artefacts on the drive:

- `<work-dir>/0.27.2-fedora-23.1459293623.log`
- `<work-dir>/0.27.2-fedora-23`
- `<work-dir>/0.27.2-fedora-23-packaging`

You can find the docker command used for the last build in the log file:

    $ cat <work-dir>/.mesos/temp/0.27.2-fedora-23.1459293623.log | grep 'docker run'
    docker run -ti -v /Users/rad/.mesos/temp/0.27.2-fedora-23-packaging:/mesos-deb-packaging -v /Users/rad/.mesos/temp/0.27.2-fedora-23:/mesos-src mesos-docker-build-fedora-23 /bin/bash -c 'cd /mesos-deb-packaging && ./build_mesos --src-dir /mesos-src; exit $?'

Copy everything until `-c`, paste in your terminal and run. In the container:

    cd /mesos-deb-packaging && ./build_mesos --src-dir /mesos-src

You are set for debugging.

## Command line options

To be added.
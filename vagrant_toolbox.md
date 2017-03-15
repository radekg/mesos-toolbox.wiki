## vagrant-toolbox.py

Launch a local Vagrant cluster using Mesos built with `mesos-toolbox` and marathon built with `marathon-toolbox`.

### Prerequisites

In order to launch a cluster, Mesos and Marathon have to be prebuilt. As an example, to build Mesos for Ubuntu Xenial:

    mesos-toolbox.py show-releases
    mesos-toolbox.py build --mesos-version 1.2.0 --os ubuntu:xenial

To build Marathon 1.4.1:

    marathon-toolbox.py build --marathon-version v1.4.1

For more details, follow [mesos-toolbox.py](https://github.com/AppMinistry/mesos-toolbox/wiki/mesos-toolbox.py) and [marathon-toolbox.py](https://github.com/AppMinistry/mesos-toolbox/wiki/marathon-toolbox.py) instructions.

### Launching a new cluster

    vagrant-toolbox.py up --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

These three arguments are required for every vagrant-toolbox.py command.

### Commands

vagrant-toolbox.py commands map directly to Vagrant commands with an exception of `vagrant <command> <machine>` where the `<machine>` is given as `--machine` argument to vagrant-toolbox.py. Only the relevant Vagrant commands are supported by `vagrant-toolbox.py`.

#### up

Start a cluster:

    vagrant-toolbox.py up --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### destroy-f

Destroy the cluster:

    vagrant-toolbox.py destroy-f --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### halt

Halt a running cluster:

    vagrant-toolbox.py halt --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### provision

Provision the cluster:

    vagrant-toolbox.py provision --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### resume

Resume a stopped cluster:

    vagrant-toolbox.py resume --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### ssh

SSH to the machine:

    vagrant-toolbox.py ssh --machine mesos-master1 --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### status

Show cluster status:

    vagrant-toolbox.py status --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### suspend

Suspend the cluster:

    vagrant-toolbox.py suspend --mesos-build 1.2.0 --marathon-build v1.4.1 --os ubuntu:xenial

#### check-this-system

Verify that all the required dependencies are installed.

    $ ./vagrant-toolbox.py check-this-system
    INFO:vagrant-toolbox.py:Checking dependencies:
    INFO:vagrant-toolbox.py: -> Vagrant? : Yes

### Machine naming and selection

Machines are given their names using the following pattern.

For every consensus server, the machine name is `consensus$index` where `$index` is a sequence number starting at `0`. If there are `3` consensus machines, machine names will be: `consensus0`, `consensus1`, `consensus2`. Consensus machines host your ZooKeeper, the valid number of consensus servers is `1`, `3` or `5`.

For every master, the machine name is `mesos-master$index` where `$index` is a sequence number starting at `0`. If there are `3` masters, machine names will be: `mesos-master0`, `mesos-master1`, `mesos-master2`.

For every agent, the machine name is `mesos-agent$index` where `$index` is a sequence number starting at `0`. If there are `3` agents, machine names will be: `mesos-agent0`, `mesos-agent1`, `mesos-agent2`.

Every command supports the `--machine` argument. For example, to only destroy an agent `mesos-agent1`, execute:

    vagrant-toolbox.py destroy-f --machine mesos-agent1 --mesos-build ... --marathon-build ... --os ...

### Choosing the number of masters and agents

The number of masters and agents to launch is dictated by the number of IP addresses assigned for master and agent nodes. The details further on.

### Command arguments

- `--mesos-build`: Mesos version number to launch the cluster with, no default; the build must exist
- `--marathon-build`: Marathon version number to launch the cluster with, no default; the build must exist
- `--mesos-packages-dir`: local directory containing Mesos builds, same as `mesos-toolbox --packages-dir` option
- `--marathon-packages-dir`: local directory containing Marathon builds, same as `marathon-toolbox --packages-dir` option 
- `--os`: which operating system to launch the cluster for
- `--docker-templates`: same as `mesos-toolbox --docker-templates`; used to verify that the value of `--os` is a supported operating system
- `--machine`: specify the machine to execute the command for, no default, if 
- `--deployment-name`: specify the deployment name, used internally by Consul as the `datacenter` name; default value is `vagrant`
- `--consensus-ips`: comma delimited list of IP addresses to use for consensus servers, the number of IP addresses in the list specifies the number of consensus machines to launch; for example: `--consensus-ips 192.168.33.97,192.168.33.98,192.168.33.99` will launch `consensus0` with IP `192.168.33.97`, `consensus1` with `192.168.33.98` and `consensus2` with IP `192.168.33.99`; default `192.168.33.99`
- `--master-ips`: comma delimited list of IP addresses to use for masters, the number of IP addresses in the list specifies the number of masters to launch; for example: `--master-ips 192.168.33.100,192.168.33.110` will launch `mesos-master0` with IP `192.168.33.100` and `mesos-master1` with IP `192.168.33.110`; default `192.168.33.100`
- `--agent-ips`: comma delimited list of IP addresses to use for agents, the number of IP addresses in the list specifies the number of agents to launch; for example: `--agent-ips 192.168.33.101,192.168.33.102` will launch `mesos-agent0` with IP `192.168.33.101` and `mesos-agent1` with IP `192.168.33.102`; default `192.168.33.101,192.168.33.102`
- `--consensus-memory`: how much RAM should each consensus server have, in MB; default `512`
- `--master-memory`: how much RAM should each master node have, in MB; default `1024`
- `--agent-memory`: how much RAM should each agent node have, in MB; default `2048`

---
title: Local testbed
group: getting-started
description: Run a small IoT-LAB on one Linux machine, with your own nodes on a switch, between quick tests on a desk and tests on the testbed. The CLI tools and the web portal work as on IoT-LAB.
---

The local testbed is a small IoT-LAB on one Linux machine: the services of a main server
(REST API, OAR scheduler, LDAP, DNS, web portal) and of one site (site manager, DHCP, TFTP,
NFS, websocket) run in Docker, your nodes are on a switch connected to a dedicated Ethernet
interface (a USB adapter is enough). It has one user, you, and no SSH frontend or VPN: the
[CLI tools]({{ site.baseurl }}{% link docs/tools/cli.md %}) and the web portal talk to the
REST API on your machine, which reaches the nodes directly.

The same CLI tools, API, web portal and node images as the testbed: an experiment running on
your desk runs on IoT-LAB. Use it to bring up a board that IoT-LAB doesn't have, or to test
without waiting for the nodes of a site.

It is set up by the Ansible playbooks of the public
[iot-lab-testbed](https://github.com/iot-lab/iot-lab-testbed) repository, the same that
deploy IoT-LAB. The complete documentation is
[doc/LOCAL_TESTBED.md](https://github.com/iot-lab/iot-lab-testbed/blob/main/doc/LOCAL_TESTBED.md);
this page gives the overview.

## What you need

- a machine with Debian 12 or 13, or Ubuntu 24.04 or later, x86_64, with NetworkManager, and
  10 to 30 GB of disk for the configuration, the images and the results
- Docker with the compose plugin, rsync, iptables, Ansible (ansible-core 2.15 or later)
- an Ethernet interface for the nodes only, not connected to another network: the testbed
  runs a DHCP server on it. A USB adapter goes directly on the machine, not on a USB hub
- an SSH key pair in `~/.ssh`
- nodes and a switch

| Nodes | Boot | Power |
|---|---|---|
| Raspberry Pi 2, 3, 4 | SD card written by a playbook | own supply, or PoE |
| Raspberry Pi 5 | network boot of its EEPROM | own supply, or PoE |
| IoT-LAB A8 | U-Boot of its NAND | own supply, or PoE |
| NVIDIA Jetson Nano, Orin | network boot of their firmware | PoE |

Two power modes: `manual`, nodes on their own supply with any switch, and `poe`, a managed
PoE switch of the types used by IoT-LAB (Cisco, SG350, Juniper, TP-Link) that power cycles
the nodes.

A gateway node drives an open node, a board such as an nRF52840DK connected to it by USB. Open
Linux nodes run your experiment themselves.

## Setup

``` bash
$ git clone https://github.com/iot-lab/iot-lab-testbed.git
$ cd iot-lab-testbed
$ ansible-galaxy collection install -r requirements.yml
$ cp conf/local/local.yml.example conf/local/local.yml
$ vi conf/local/local.yml        # interface of the nodes, nodes
$ ./iotlab-local preflight       # what to fix first
$ ./iotlab-local setup
```

`./iotlab-local` is the front end of the testbed: it checks your machine, your configuration
and your sudo password, runs the playbooks and says what failed, why and what to do. `setup`
configures this machine (a network bridge for the nodes, the NFS server module, the
containers), builds the web portal and is safe to run again after a change of
`conf/local/local.yml`.

`conf/local/local.yml` lists your nodes:

``` yaml
nodes:
  - group: custom
    node_id: 1
    alias: nrf52840dk-1
    hwaddr: "dc:a6:32:fb:c1:ef"
    archi: nrf52840dk:multi
    gw_type: rpi4
    cn_type: "no"
```

Then write the SD card of a Raspberry Pi, and check the testbed and its nodes once they boot:

``` bash
$ ./iotlab-local sdcard nrf52840dk-1 /dev/sdX
$ ./iotlab-local check
```

## Web portal

The web portal is on [http://localhost:8080/testbed/](http://localhost:8080/testbed/),
without login: you are the user of the testbed. It has the dashboard of your experiments, the
new experiment form (nodes, firmwares, monitoring profiles, the image of the open Linux
nodes), the status of the nodes, the serial terminals, the web shell of the open Linux nodes
and your personal tokens for the CLI tools and scripts. It has no signup, password reset,
logout or administration pages.

Anything that can reach port 8080 of this machine acts as you: the local testbed is meant for
a single-user machine. The port listens on `127.0.0.1` only; from another machine, use an SSH
tunnel (`ssh -L 8080:localhost:8080 <machine>`).

## Daily commands

``` bash
$ ./iotlab-local check [<node>]           # what doesn't work, and the fix
$ ./iotlab-local stop [--force]           # refused with experiments, unless --force
$ ./iotlab-local start
$ ./iotlab-local logs <service> [-f]
$ ./iotlab-local power <node> <action>    # on, off or cycle, with a PoE switch
```

All the output of a playbook is in `~/.local/share/iotlab-local/<playbook>.log`.

To start from scratch, stop the testbed before deleting `iotlab_dir` and
`~/.local/share/iotlab-local`: containers still running would keep their old passwords.

## Run an experiment

The setup creates your account and an environment file for the CLI tools. Your `~/.iotlabrc`
of IoT-LAB is left untouched:

``` bash
$ source ~/.local/share/iotlab-local/env
$ iotlab-status --nodes
$ iotlab-experiment submit -n test -d 20 -l local,nrf52840dk,1,firmware.elf
$ nc nrf52840dk-1 20000         # serial port of the open node
$ ssh root@nrf52840dk-1         # the gateway
```

The site is named `local`, the nodes `<group>-<id>.local.iotlab.internal`, with short names
such as `custom-1` and their aliases. A version of the CLI tools that does not know the domain
of the local testbed builds wrong node names from `-l local,...`: select the nodes by their
properties instead (`-l 1,archi=<archi>+site=local,firmware.elf`).

## Limits

- One user (you), not an administrator; no mail server.
- No SSH frontend: no user scripts (`iotlab-experiment script`) and no experiment firewall.
- No https, no cameras, no streaming of the measures, no monitoring of the testbed.
- The Yocto images of the open Linux nodes are not downloaded by the setup: only images
  already downloaded beside the repository are installed. The IoT-LAB OCI images are pulled
  from Docker Hub.

See [doc/LOCAL_TESTBED.md](https://github.com/iot-lab/iot-lab-testbed/blob/main/doc/LOCAL_TESTBED.md)
for the power modes, the SD cards of the Raspberry Pi, the addresses, the updates and the
troubleshooting.

---
title: Local testbed
group: tools
description: Build a small IoT-LAB of your own on one Linux machine, between quick tests on your desk and experiments on the full testbed. The services of the testbed run in Docker on this machine, your nodes are on a switch, and the CLI tools and the web portal work as on IoT-LAB.
---

## Overview

The local testbed is a small IoT-LAB on one Linux machine. The services of the main server (REST API, OAR scheduler, LDAP, DNS, web portal) and of one site (site manager, DHCP, TFTP, NFS, websocket) run in Docker on this machine; the nodes are on a switch connected to a dedicated Ethernet interface. You are its only user: no SSH frontend, no VPN, the CLI tools talk to the REST API on `127.0.0.1` and the machine reaches the nodes directly.

It is set up by the Ansible playbooks of the [iot-lab-testbed](https://github.com/iot-lab/iot-lab-testbed) repository, the same that deploy IoT-LAB. Its documentation, [doc/LOCAL_TESTBED.md](https://github.com/iot-lab/iot-lab-testbed/blob/main/doc/LOCAL_TESTBED.md), has all the details: this page is an introduction.

## Requirements

* A Linux machine: Debian 12/13 or Ubuntu 24.04 and later, x86_64, with NetworkManager, and 10 to 30 GB of disk for the configuration, the images and the results.
* Docker with the compose plugin, rsync, iptables, Ansible (ansible-core 2.15 or later) and the collections of the repository.
* An Ethernet interface for the nodes only (USB adapter or second network card), not connected to any other network: the testbed runs a DHCP server on it.
* A switch for the nodes: any switch when the nodes have their own power supply, or a managed PoE switch of the types used by IoT-LAB (Cisco, SG350, Juniper, TP-Link) to power the nodes from the testbed.
* An SSH key pair in `~/.ssh`.

Supported nodes:

* gateways with their open node (MCU board): Raspberry Pi 2, 3, 4 and 5 gateways, IoT-LAB A8 gateways, with or without a control node;
* open Linux nodes behind a gateway with a control node;
* open Linux nodes without gateway, on a PoE switch: NVIDIA Jetson Nano and Jetson Orin, Raspberry Pi 4 and 5.

Each node needs a one-time boot setup (an SD card for the Raspberry Pi 2, 3 and 4, network boot for the others), described in the [Nodes section](https://github.com/iot-lab/iot-lab-testbed/blob/main/doc/LOCAL_TESTBED.md#nodes) of the documentation.

## Quick start

Clone the repository, describe your nodes and the interface of the nodes in `conf/local/local.yml`, then set the testbed up:

```bash
$ git clone https://github.com/iot-lab/iot-lab-testbed.git
$ cd iot-lab-testbed
$ ansible-galaxy collection install -r requirements.yml
$ cp conf/local/local.yml.example conf/local/local.yml
$ vi conf/local/local.yml        # nodes_interface, nodes
$ ./iotlab-local setup           # preflight, install or update, check
```

`./iotlab-local setup` asks for your sudo password: it configures this machine (a network bridge for the nodes, the NFS server module, the containers). Run it again after a change of `conf/local/local.yml`. Then check the nodes: when one does not work, it names the step that fails and the fix.

```bash
$ ./iotlab-local check
$ ./iotlab-local check <node>
```

`./iotlab-local` also starts and stops the testbed, shows the logs of a service and powers a node on a PoE switch (`./iotlab-local power <node> on|off|cycle`).

## Web portal

The web portal is on [http://localhost:8080/testbed/](http://localhost:8080/testbed/), without login: you are the default user of the testbed. It has the experiments, the nodes, the monitoring profiles, the firmwares, the serial terminals, the web shell of the open Linux nodes and your personal tokens.

Anything that can reach port 8080 of this machine acts as you: the local testbed is meant for a single-user machine. The port listens on `127.0.0.1` only; from another machine, use an SSH tunnel (`ssh -L 8080:localhost:8080 <machine>`).

## CLI tools

Load the environment of the local testbed, then use the [CLI tools]({{ '/docs/tools/cli' | relative_url }}) as on IoT-LAB:

```bash
$ source ~/.local/share/iotlab-local/env
$ iotlab-status --nodes
$ iotlab-experiment submit -n test -d 20 -l local,custom,1,firmware.elf
$ nc custom-1 20000              # serial port of the open node
$ ssh root@custom-1              # the gateway, with your key
```

The environment points the CLI tools to the local API and to its own credentials: your `~/.iotlabrc` of IoT-LAB is never touched. The site is named `local`, the nodes `<group>-<id>.local.iotlab.internal`, with short names such as `custom-1`. A version of the CLI tools that does not know the domain of the local testbed builds wrong node names from `-l local,custom,1`: select the nodes by their properties instead (`-l 1,archi=<archi>+site=local,firmware.elf`).

## Limits

* One user (you), not an administrator; no signup, password reset or administration pages in the web portal, no mail server.
* No SSH frontend: no user scripts (`iotlab-experiment script`) and no experiment firewall.
* No https, no cameras, no streaming of the measures, no monitoring of the testbed.
* The Yocto images of the open Linux nodes are not downloaded by the setup: only images already downloaded beside the repository are installed.

See [doc/LOCAL_TESTBED.md](https://github.com/iot-lab/iot-lab-testbed/blob/main/doc/LOCAL_TESTBED.md) for the power modes, the SD cards of the Raspberry Pi, the addresses, the updates and the troubleshooting.

---
board: NVIDIA Jetson Orin
group: boards
---

The [NVIDIA Jetson Orin](https://developer.nvidia.com/embedded/jetson-modules) is a single board computer with a GPU, for AI and video processing at the edge. On IoT-LAB, it is an open Linux node: your experiment runs directly on it, with root access.

<!-- photo of the board to add: assets/images/boards/jetson-orin.jpg -->

## Hardware

* CPU: Arm Cortex-A78AE
* GPU: NVIDIA Ampere
* Memory: <!-- memory of the deployed module: to complete -->
* Ethernet

## Deployment

The nodes are deployed in [Saclay]({{ site.baseurl }}{% link docs/deployment/saclay.md %}), under the names `jetson-orin-<id>`. They are powered by the PoE switch of the site, through a splitter: they have no gateway and no control node, so no consumption or radio monitoring.

## Operating system

The board boots Ubuntu 22.04 (Jetson Linux R36, the system of NVIDIA for this board) over the network, with the CUDA driver and Docker. You can boot your own image built on top of it. See [Linux]({{ site.baseurl }}{% link docs/os/linux.md %}) and the [tutorial]({{ site.baseurl }}{% link learn/tutorials/linux/build-your-own-image.md %}).

## Use it

Submit an experiment, then log in from the SSH frontend of the site:

``` bash
$ iotlab-experiment submit -n gpu -d 30 -l saclay,jetson-orin,1
$ ssh <login>@saclay.iot-lab.info
<login>@saclay:~$ ssh root@jetson-orin-1
```

The node boots at the start of the experiment: wait for it with `iotlab-experiment wait`.

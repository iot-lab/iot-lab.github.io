---
title: Linux
group: os
---

## Description

The open Linux nodes of IoT-LAB (the IoT-LAB A8-M3 boards, and the Raspberry
Pi and NVIDIA Jetson nodes where a site deploys them) boot a Debian or
Ubuntu system over the network. The root filesystem is an OCI image, built
with Docker by the [iot-lab-open-linux](https://github.com/iot-lab/iot-lab-open-linux)
repository: the same image you can pull, inspect and extend on your
computer. You can also boot your own image, built on top of the IoT-LAB
one, see [Your own image](#your-own-image).

The images are Debian 13 (trixie), except on the NVIDIA Jetson nodes, which need
the Ubuntu system of NVIDIA ([Jetson Nano]({{ site.baseurl }}{% link docs/boards/nvidia-jetson-nano.md %}),
[Jetson Orin]({{ site.baseurl }}{% link docs/boards/nvidia-jetson-orin.md %})).

The nodes of the sites that are not migrated yet still boot the deprecated
[Yocto]({{ site.baseurl }}{% link docs/os/yocto.md %}) image.

## Images of the nodes

<table class="table table-striped">
    <thead>
        <tr>
            <th scope="col">Node</th>
            <th scope="col">Default image</th>
            <th scope="col">System</th>
            <th scope="col">Platform</th>
            <th scope="col">Docker</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>IoT-LAB A8-M3</th>
            <td><code>fitiotlab/iot-lab-open-linux-iotlab</code></td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm/v7</code></td>
            <td>no</td>
        </tr>
        <tr>
            <th>Raspberry Pi 4</th>
            <td><code>fitiotlab/iot-lab-open-linux-iotlab</code></td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm/v7</code></td>
            <td>yes</td>
        </tr>
        <tr>
            <th>Raspberry Pi 5</th>
            <td><code>fitiotlab/iot-lab-open-linux-iotlab</code></td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm64</code></td>
            <td>yes</td>
        </tr>
        <tr>
            <th>NVIDIA Jetson Nano</th>
            <td><code>fitiotlab/iot-lab-open-linux-jetson-nano</code></td>
            <td>Ubuntu 18.04 (Jetson Linux R32)</td>
            <td><code>linux/arm64</code></td>
            <td>yes</td>
        </tr>
        <tr>
            <th>NVIDIA Jetson Orin</th>
            <td><code>fitiotlab/iot-lab-open-linux-jetson-orin</code></td>
            <td>Ubuntu 22.04 (Jetson Linux R36)</td>
            <td><code>linux/arm64</code></td>
            <td>yes</td>
        </tr>
    </tbody>
</table>

The images are on [Docker Hub](https://hub.docker.com/u/fitiotlab). Their
version is the `org.iot-lab.linux-base.version` label; the sites run version
`1.0.4`.

On the A8-M3 nodes, the image provides the tools of the M3 co-microcontroller:
`iotlab_flash`, `iotlab_reset`, `iotlab_debug`, and its serial port
`/dev/iotlab/ttyA8_M3`.

## Root filesystem of the nodes

- Each node of an experiment gets its own root filesystem, writable, as
  root. What you install or change on a node is on that node only.
- It is removed at the end of the experiment: the next experiment on the
  node starts from the image again.
- `/root/shared` is your `~/shared` directory of the SSH frontend, mounted
  on every node of your experiments: put there what all the nodes need, or
  what you want to keep.

With the Yocto image, the nodes of an experiment shared one root
filesystem. To have the same software on all the nodes now:

- build it in [your own image](#your-own-image): every node of the
  experiment boots it;
- or install it on all the nodes at once from the frontend with the
  [SSH CLI]({{ site.baseurl }}{% link docs/tools/ssh-cli.md %}):
  `iotlab-ssh run-cmd "apt-get install -y <package>"`;
- or put your programs and data in `~/shared`.

## Web shell

Open a root shell on a node without SSH client or key:

- in the web portal, click `Open Shell` on the node in the view of your running experiment
- from your computer, with [ws-cli-tools](https://github.com/iot-lab/ws-cli-tools):

  ```bash
  iotlab-ws-shell a8-1.grenoble
  ```

Each key goes to the shell, Ctrl-C included, and interactive programs such as `vi` or
`top` work. The shell is closed at the end of the experiment, and after 30 minutes
without activity. The shell uses a key of the testbed added to the node at the start of the
experiment: removing it from `/root/.ssh/authorized_keys` or changing the ssh host keys
stops the web shell for that experiment.

## Docker

The Raspberry Pi and Jetson images run a Docker daemon. Each node gets an
empty 16 GB disk for it (`/var/lib/docker`), created at the start of the
experiment and removed at its end: the images you pull or build on a node
are not kept for the next experiment. The A8-M3 nodes don't run Docker.

## Your own image

You can boot your own image on the open Linux nodes of an experiment: an
OCI image on Docker Hub, built `FROM` the IoT-LAB base image of the node
type.
The [tutorial]({{ site.baseurl }}{% link learn/tutorials/linux/build-your-own-image.md %})
goes through a first one.

### Build

- Start `FROM` the IoT-LAB base image of the node type, at the version of
  the site:

  <table class="table table-striped">
      <thead>
          <tr>
              <th scope="col">Node</th>
              <th scope="col">Base image</th>
              <th scope="col">Platform</th>
          </tr>
      </thead>
      <tbody>
          <tr><th>IoT-LAB A8-M3, Raspberry Pi 4</th><td><code>fitiotlab/iot-lab-open-linux-base:1.0.4</code></td><td><code>linux/arm/v7</code></td></tr>
          <tr><th>Raspberry Pi 5</th><td><code>fitiotlab/iot-lab-open-linux-base:1.0.4</code></td><td><code>linux/arm64</code></td></tr>
          <tr><th>NVIDIA Jetson Nano</th><td><code>fitiotlab/iot-lab-open-linux-jetson-nano:1.0.4</code></td><td><code>linux/arm64</code></td></tr>
          <tr><th>NVIDIA Jetson Orin</th><td><code>fitiotlab/iot-lab-open-linux-jetson-orin:1.0.4</code></td><td><code>linux/arm64</code></td></tr>
      </tbody>
  </table>

  The base image has the system and what a node needs to work in IoT-LAB
  (SSH, `/root/shared`, the tools of the co-microcontroller, Docker where
  available), not the development tools of the default image: install the
  packages your experiment needs.

  ```docker
  FROM fitiotlab/iot-lab-open-linux-base:1.0.4
  RUN apt-get update \
      && apt-get install -y --no-install-recommends htop tcpdump \
      && rm -rf /var/lib/apt/lists/*
  COPY rootfs/ /
  ```

- Keep its `org.iot-lab.linux-base.version` label: an image without it, or
  with another version than the site, is not booted.
- Don't change `/boot/iotlab`: the nodes boot the kernel of the site, the
  kernel modules in the image must match it.
- Build for the platform of the node type, with
  [Docker buildx](https://docs.docker.com/build/building/multi-platform/),
  and push the image to Docker Hub, public.

### Boot it in an experiment

Add `image=<image>` to the nodes in the experiment submission (CLI tools
3.4.0 or later), Docker Hub by default:

```bash
iotlab-experiment submit -n my-image -d 30 -l grenoble,a8,1-5,image=docker.io/<you>/my-image:1
```

In the web portal, set it with the image badge of the node group, as a
firmware. One image per node type of the experiment.

At the start of the experiment, the site pulls the image and boots it on
the nodes. The pull is part of the start: a large image makes it longer.

### Limits

- 4 GB to download (compressed layers), 8 GB unpacked.
- Public images of Docker Hub only.
- The nodes boot the default IoT-LAB image when your image is refused:
  too large, without the label, for another platform, or a node type that
  can't boot an image. The reason is in
  `~/.iot-lab/<experiment id>/log/user-image.log`.
- An image built on another version of the IoT-LAB image than the site's
  is not booted either: check the label (one version per platform of the
  image) before submitting,

  ```bash
  {% raw %}docker buildx imagetools inspect docker.io/<you>/my-image:1 \
      --format '{{ range .Image }}{{ index .Config.Labels "org.iot-lab.linux-base.version" }} {{ end }}'{% endraw %}
  ```

## Files of an experiment

In `~/.iot-lab/<experiment id>/` on the SSH frontend, beside the
monitoring data (`consumption/`, `radio/`, `sniffer/`):

- `journal/<node>/`: the system journal of each open Linux node, copied at
  the end of the experiment, read it with
  `journalctl -D ~/.iot-lab/<experiment id>/journal/<node>/<machine id>`;
- `log/user-image.log`: the pull of your image, or why the default image
  was booted;
- `log/<node>.log`: the power and boot events of the Raspberry Pi and
  Jetson nodes.

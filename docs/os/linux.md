---
title: Linux
group: os
---

## Description

The open Linux nodes of IoT-LAB (the IoT-LAB A8-M3 boards, and the Raspberry
Pi and NVIDIA Jetson nodes) boot a Linux system over the network. Two kinds
of images:

- the OCI images, built with Docker
  (see [iot-lab-open-linux](https://github.com/iot-lab/iot-lab-open-linux)):
  the same image you can pull, inspect and extend on your computer. You can
  also boot your own image, built on top of the IoT-LAB one, see
  [Your own image](#your-own-image);
- the [Yocto]({{ site.baseurl }}{% link docs/os/yocto.md %}) images of the
  IoT-LAB A8-M3 and Raspberry Pi 3 nodes, in one or two Yocto versions per
  site.

The A8-M3 and Raspberry Pi 3 nodes boot the Yocto image of the site by
default, and the image you choose for an experiment: see
[Image of an experiment](#image-of-an-experiment). The other nodes boot an
OCI image.

The OCI images are Debian 13 (trixie), except on the NVIDIA Jetson nodes,
which need the Ubuntu system of NVIDIA
([Jetson Nano]({{ site.baseurl }}{% link docs/boards/nvidia-jetson-nano.md %}),
[Jetson Orin]({{ site.baseurl }}{% link docs/boards/nvidia-jetson-orin.md %})).

## Images of the nodes

<table class="table table-striped">
    <thead>
        <tr>
            <th scope="col">Node</th>
            <th scope="col">Default image</th>
            <th scope="col">Other images</th>
            <th scope="col">System of the OCI image</th>
            <th scope="col">Platform</th>
            <th scope="col">Docker</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>IoT-LAB A8-M3</th>
            <td>Yocto (<code>yocto:walnascar</code>)</td>
            <td>other Yocto version of the site, <code>oci</code>
                (<code>fitiotlab/iot-lab-open-linux-iotlab</code>), your own image</td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm/v7</code></td>
            <td>no</td>
        </tr>
        <tr>
            <th>Raspberry Pi 3</th>
            <td>Yocto (<code>yocto:walnascar</code>)</td>
            <td>other Yocto version of the site, <code>oci</code> where the site offers it</td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm/v7</code></td>
            <td>no</td>
        </tr>
        <tr>
            <th>Raspberry Pi 4</th>
            <td><code>fitiotlab/iot-lab-open-linux-iotlab</code></td>
            <td>your own image</td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm/v7</code></td>
            <td>yes</td>
        </tr>
        <tr>
            <th>Raspberry Pi 5</th>
            <td><code>fitiotlab/iot-lab-open-linux-iotlab</code></td>
            <td>your own image</td>
            <td>Debian 13 (trixie)</td>
            <td><code>linux/arm64</code></td>
            <td>yes</td>
        </tr>
        <tr>
            <th>NVIDIA Jetson Nano</th>
            <td><code>fitiotlab/iot-lab-open-linux-jetson-nano</code></td>
            <td>your own image</td>
            <td>Ubuntu 18.04 (Jetson Linux R32)</td>
            <td><code>linux/arm64</code></td>
            <td>yes</td>
        </tr>
        <tr>
            <th>NVIDIA Jetson Orin</th>
            <td><code>fitiotlab/iot-lab-open-linux-jetson-orin</code></td>
            <td>your own image</td>
            <td>Ubuntu 22.04 (Jetson Linux R36)</td>
            <td><code>linux/arm64</code></td>
            <td>yes</td>
        </tr>
    </tbody>
</table>

The OCI images are on [Docker Hub](https://hub.docker.com/u/fitiotlab).
Their version is the `org.iot-lab.linux-base.version` label; the sites run
version `1.0.4`. The default image and the images offered can differ
between sites: `iotlab-status --images --site <site>` lists the Yocto
versions of a site and the default of each node type
([Image of an experiment](#image-of-an-experiment)).

On the A8-M3 nodes, the image provides the tools of the M3 co-microcontroller:
`iotlab_flash`, `iotlab_reset`, `iotlab_debug`, and its serial port
`/dev/iotlab/ttyA8_M3`.

## Image of an experiment

The A8-M3 and Raspberry Pi 3 nodes boot, for each experiment, the image you
choose with the `image=` association of the nodes (the next CLI tools
release, or the image of the node group in the web portal):

<table class="table table-striped">
    <thead>
        <tr>
            <th scope="col"><code>image=</code></th>
            <th scope="col">Image booted</th>
        </tr>
    </thead>
    <tbody>
        <tr><th>nothing, or <code>default</code></th><td>the default image of the node type on the site</td></tr>
        <tr><th><code>yocto:&lt;distro&gt;</code></th><td>the Yocto image of the site in that version, e.g. <code>yocto:walnascar</code>, <code>yocto:dunfell</code></td></tr>
        <tr><th><code>oci</code></th><td>the IoT-LAB OCI image of the node type (Debian 13)</td></tr>
        <tr><th><code>oci:&lt;reference&gt;</code></th><td>your own OCI image, see <a href="#your-own-image">Your own image</a></td></tr>
    </tbody>
</table>

```bash
iotlab-status --images --site grenoble
iotlab-experiment submit -n walnascar -d 30 -l grenoble,a8,1-5,image=yocto:walnascar
iotlab-experiment submit -n debian -d 30 -l grenoble,a8,1-5,image=oci
```

`iotlab-status --images --site <site>` gives, per node architecture, the
Yocto versions the site offers (`distros`) and the default one (`default`,
none when the default is not a Yocto image). The kernel and the root
filesystem come from the same image, so that the kernel modules match.

- A value the site doesn't offer is refused at the submission. A distro
  removed before the start of a scheduled experiment boots the default
  image, see `user-image.log`.
- One experiment boots at most 4 different images per site.
- A bare image reference (`image=docker.io/<you>/my-image:1`) is read as
  `oci:<reference>`; it is deprecated, write `oci:` before it. Write
  `oci:<reference>` if your Docker Hub repository is named `oci` or
  `yocto`.
- At the end of the experiment the nodes go back to their default image.
- The Raspberry Pi 4 and 5 and the Jetson nodes boot their OCI image, or
  your own image with `oci:<reference>`.

## Root filesystem of the nodes

- Each node of an experiment gets its own root filesystem, writable, as
  root. What you install or change on a node is on that node only.
- It is removed at the end of the experiment: the next experiment on the
  node starts from the image again.
- `/root/shared` is your `~/shared` directory of the SSH frontend, mounted
  on every node of your experiments: put there what all the nodes need, or
  what you want to keep.
- The writes of all the nodes of an experiment on a site share a disk of
  10 GB: once it is full, a write on any of them fails with
  `No space left on device`. The disk is removed at the end of the
  experiment. Keep large data in `/root/shared`.

This holds for the Yocto images too: the nodes of an experiment no longer
share one root filesystem. To have the same software on all the nodes:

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
without activity.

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

Add `image=oci:<image>` to the nodes in the experiment submission (the
next CLI tools release; 3.4.0 takes `image=<image>`, now deprecated), Docker
Hub by default:

```bash
iotlab-experiment submit -n my-image -d 30 -l grenoble,a8,1-5,image=oci:docker.io/<you>/my-image:1
```

In the web portal, set it as the image of the node group. At most 4
different images per site in an experiment; the node groups with the same
image boot the same pulled image.

At the start of the experiment, the site pulls the image and boots it on
the nodes. The pull is part of the start: a large image makes it longer.

### Limits

- 4 GB to download (compressed layers), 6 GB unpacked: a larger image is
  refused, the nodes boot their default image, and
  `user-image.log` gives its size, e.g.
  `<node>: image <reference> too large (6.20 GB, at most 6.00 GB), default image used`.
- Your writes on the nodes count in the 10 GB disk of the experiment
  ([Root filesystem of the nodes](#root-filesystem-of-the-nodes)).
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

- `journal/<node>/`: the system journal of each open Linux node booting an
  OCI image (the Yocto images keep it in memory), copied at the end of the
  experiment, read it with
  `journalctl -D ~/.iot-lab/<experiment id>/journal/<node>/<machine id>`;
- `log/user-image.log`: the pull of your image, or why the default image
  was booted instead of the image of the experiment;
- `log/<node>.log`: the power and boot events of the Raspberry Pi and
  Jetson nodes.

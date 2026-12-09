---
title: Yocto
group: os
---

The Yocto images stay in IoT-LAB beside the OCI images: the gateways of the
nodes boot one (chosen by the IoT-LAB team), and the IoT-LAB A8-M3 and
Raspberry Pi 3 open Linux nodes boot the Yocto image of the site by default.
Two Yocto versions are supported: **walnascar** (Yocto 5.2, the default) and
**dunfell** (Yocto 3.1). For each experiment you choose a Yocto version of
the site (`image=yocto:<distro>`) or an OCI image (`image=oci`,
`image=oci:<reference>`): see
[Image of an experiment]({{ site.baseurl }}{% link docs/os/linux.md %}#image-of-an-experiment).
{:.alert .alert-info}

## Description

The Yocto Project is an open-source project which allows the creation of embedded Linux distributions. The project was announced by the Linux Foundation in 2010 and launched in March, 2011, in collaboration with 22 organizations. It uses a build system based on the [OpenEmbedded](https://www.openembedded.org/) (OE) project, which uses the BitBake tool, to construct complete Linux images. The BitBake and OE components combine together to form a reference build host, historically known as Poky. You can also build U-boot bootloader and Linux Kernel as well.


## Support for Linux boards

#### Boot and filesystem

The Linux nodes boot over the network: the U-Boot bootloader of the NAND
flash memory (A8 hardware) or of the SD card (Raspberry Pi 3 hardware) fetches
the Linux kernel from the TFTP server, and the kernel mounts its root
filesystem from the NFS server. The kernel and the root filesystem come from
the same Yocto build. Each node of an experiment gets its own writable root
filesystem on top of the image, removed at the end of the experiment: a
package installed on one node is not on the others (`/root/shared` is shared
by the nodes, see [Linux]({{ site.baseurl }}{% link docs/os/linux.md %}#root-filesystem-of-the-nodes)).


#### Software support

We provide a Yocto Github repository [here](https://github.com/iot-lab/iot-lab-yocto) from which we generate custom Linux images, kernel and bootloader. We have created a **meta-iotlab** layer which contains all customizations for IoT-LAB testbed like SSH keys management or IPv6 configuration. The open Linux images of two boards:


<table class="table table-striped">
    <thead>
        <tr>
            <th scope="col">Hardware</th>
            <th scope="col">Yocto version</th>
            <th scope="col">Linux</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>IoT-LAB A8-M3</th>
            <td>walnascar (<code>yocto:walnascar</code>), dunfell (<code>yocto:dunfell</code>)</td>
            <td>6.12 (walnascar), 5.4 (dunfell)</td>
        </tr>
        <tr>
            <th>Raspberry Pi 3</th>
            <td>walnascar (<code>yocto:walnascar</code>), dunfell (<code>yocto:dunfell</code>)</td>
            <td>6.6 (walnascar), 5.4 (dunfell)</td>
        </tr>
    </tbody>
</table>

The versions a site offers and its default: `iotlab-status --images --site <site>`.

We provide a default list of packages (eg. Opkg package manager):

* [minimal](https://github.com/iot-lab/iot-lab-yocto/blob/master/meta-iotlab/recipes-core/images/iotlab-image.inc)
* [package groups](https://github.com/iot-lab/iot-lab-yocto/blob/master/meta-iotlab/recipes-core/packagegroups/linux-node-packagegroup.bb)

You can of course ask us to add packages or Linux kernel module support for your needs. You also have the possibility to build your own packages with our repository and install them on the nodes during the experiment.

---
title: CLI
group: tools
description: IoT-LAB testbed provides a REST API client in the form of command-line tools. Indeed you should easily perform the main testbed features and it’s a good way to automate and script your experiments.
---

## Installation

The best way to install the CLI tools on your computer is to use pip

``` bash
$ pip install --user iotlabcli
```

> We remind you that it's not mandatory to install them on your computer as they are installed by default on all IoT-LAB SSH fronted servers.

## Commands

You can find one command for each main testbed features:

* **[iotlab-auth](#auth-command)**: credentials storage
* **[iotlab-status](#status-command)**: manage testbed status informations
* **[iotlab-experiment](#experiment-command)**: manage experiment lifecycle
* **[iotlab-node](#node-command)**: manage nodes interaction like power supply management or flashing firmware
* **[iotlab-profile](#profile-command)**: manage power consumption and radio monitoring profiles

We highly recommend you to follow the [getting started tutorial](/tutorials/getting-started/cli-tools/)

### Auth command

If you don't want to specify your credentials everytime you launch a command, store them once. With your login, `iotlab-auth` asks your password, creates a personal token of the REST API and stores it in the file `~/.iotlabrc` of your home directory (readable by you only) instead of the password:

``` bash
$ iotlab-auth -u <login>
```

Don't forget that you must repeat this step from each computer or IoT-LAB SSH frontend where you will use CLI tools. Each one gets its own token, named after the machine (`frontend <site>` on an SSH frontend), that you can revoke alone. Personal tokens, their scopes and their expiry are described in [Authentication]({{ '/docs/getting-started/authentication' | relative_url }}).

Choose the name, the scopes and the expiry of the token (default: the name of the machine, the scopes `read,experiments,profiles,firmwares,streaming`, 1 year):

``` bash
$ iotlab-auth -u <login> --name ci --scopes read,experiments --expires 30d
```

`--expires` takes `7d`, `30d`, `90d`, `1y`, a date `YYYY-MM-DD` (the token expires at the end of that day, UTC) or `never`. The CLI tools warn you when the stored token expires within 30 days.

Store a token created in the web portal (**Access tokens** tab of your account) instead: it is asked without echo, or read from the standard input with `-`:

``` bash
$ iotlab-auth --token
$ echo "$TOKEN" | iotlab-auth --token -
```

List your personal tokens, revoke one by its id, or revoke the stored token and remove `~/.iotlabrc` (the first two ask your password):

``` bash
$ iotlab-auth --list-tokens
$ iotlab-auth --revoke <id>
$ iotlab-auth --logout
```

The `IOTLAB_TOKEN` environment variable, when set, overrides `~/.iotlabrc`. On an API without personal tokens, `iotlab-auth -u <login>` stores your password, as before. Personal tokens need iotlabcli 3.5.0 or later; `~/.iotlabrc` keeps its format, so older versions sharing it keep working.

You can also add a SSH key to your account with the following command:
```bash
iotlab-auth --add-ssh-key
```

It will use `~/.ssh/id_rsa.pub` as default, but you can specify the identity file to use with the `-i` option. With a stored token, it asks your password: adding a key needs a right that a token has only on request.

### Status command

##### Get testbed nodes list

``` bash
$ iotlab-status --nodes
{
    "items": [
        {
            "archi": "m3:at86rf231",
            "camera": 0,
            "mobile": 0,
            "mobility_type": " ",
            "network_address": "m3-1.grenoble.iot-lab.info",
            "site": "grenoble",
            "state": "Alive",
            "uid": "2354",
            "x": "20.10",
            "y": "26.76",
            "z": "-0.04"
        },
        ...
    ]
}
```

Filter by archi, site and state
``` bash
$ iotlab-status --nodes --archi m3 --site grenoble --state Alive
```

##### Get testbed sites

It gives a list of sites with available nodes sort by archi properties

``` bash
iotlab-status --sites
```

##### Get the Yocto images of a site

The Yocto versions the open Linux nodes of a site can boot
(`image=yocto:<distro>`, see [Linux]({{ site.baseurl }}{% link docs/os/linux.md %})),
per node architecture, and the default one (the next CLI tools release):

``` bash
$ iotlab-status --images --site grenoble
{
    "a8": {
        "default": "walnascar",
        "distros": [
            "dunfell",
            "walnascar"
        ]
    },
    "rpi3": {
        "default": "dunfell",
        "distros": [
            "dunfell",
            "walnascar"
        ]
    }
}
```

`--images` needs `--site` and takes no other filter.

##### Get running experiments list

``` bash
iotlab-status --experiments-running
```

### Experiment command

##### Submit an experiment

When you submit an experiment you can choose between two modes, alias or physical submission. With alias mode your submission is based on a set of alias
nodes properties in the form of `<number>,<properties1+properties2>`. In this case, thanks to the IoT-LAB scheduler which allocate you automatically the nodes which corresponds to the properties and ensure you that they are in the same radio neighborhood.<br><br>
An example of experiment submission for a duration of 20 minutes with 10 M3 nodes on Grenoble site:<br><br>
``` bash
$ iotlab-experiment submit -n alias_example -d 20 -l 10,archi=m3:at86rf231+site=grenoble
{
    "id": 100000
}
```
You can note that when your submission is accepted the scheduler gives you an experiment id.<br><br>
For a physical submission you specify a set of nodes hostname in the form of `<site>,<archi>,<nodes_ids_list>`. We remind you that all IoT-LAB nodes hostname are in the form of `<archi>-<id>.<site>.iot-lab.info` whith as an example `m3-1.grenoble.iot-lab.info`.<br><br>
An example of experiment submission with 4 M3 nodes on Grenoble site (`m3-{1,2,3,10}.grenoble.iot-lab.info`):<br>

``` bash
$ iotlab-experiment submit -n physical_example -d 20 -l grenoble,m3,1-3+10
```
When you submit an experiment whitout specify a precise date the IoT-LAB scheduler tries to start your experiment as soon as possible (ASAP mode) and schedule automatically the experiment. It's also possible to manually schedule your experiment by specifying an epoch Linux date.<br>
``` bash
$ iotlab-experiment submit -n schedule_example -d 20 -l grenoble,m3,1-3+10 -r $(date +%s -d "1 Jan 2089 00:00:00 UTC")
```
Finally it's also possible to specify a firmware and monitoring profile association during an experiment submission. For each set of nodes you can specify it in the form of `<alias_or_physical_nodes>,<firmware_path>,<profile_name>`<br><br>
An example of experiment submission with 2 M3 nodes on Grenoble site with two different firmwares association:<br>
``` bash
$ iotlab-experiment submit -n firmware_example -d 20 -l grenoble,m3,1,firmware1.elf -l grenoble,m3,2,firmware2.elf
```
An example of experiment submission with 2 M3 nodes on Grenoble site with only one monitoring association<br>
``` bash
$ iotlab-experiment submit -n profile_example -d 20 -l 2,archi=m3:at86rf231+site=grenoble,,profile1
```
The open Linux nodes boot the image of the `image=` association (the next CLI tools release, see [Linux]({{ site.baseurl }}{% link docs/os/linux.md %})):

* nothing, or `image=default`: the default image of the node type on the site;
* `image=yocto:<distro>`: a Yocto image of the site (A8-M3 and Raspberry Pi 3 nodes), `iotlab-status --images --site <site>` lists them;
* `image=oci`: the IoT-LAB OCI image of the node type;
* `image=oci:<reference>`: your own image, an image of Docker Hub built on top of the IoT-LAB one.

A bare reference (`image=docker.io/<you>/my-image:1`, CLI tools 3.4.0) is read as `image=oci:<reference>` and is deprecated: write `oci:<reference>` if your Docker Hub repository is named `oci` or `yocto`. At most 4 different images per site in an experiment. A distro removed before the start of a scheduled experiment boots the default image, see `user-image.log`.<br>
``` bash
$ iotlab-experiment submit -n yocto_example -d 20 -l grenoble,a8,1-2,image=yocto:walnascar
$ iotlab-experiment submit -n image_example -d 20 -l grenoble,a8,1-2,image=oci:docker.io/<you>/my-image:1
```

##### Wait for an experiment

When your experiment submission is accepted the scheduler will start the deployment. You have to wait until your experiment is ready with the state `Running`. We provide a command which is blocked pending good state<br><br>
``` bash
$ iotlab-experiment wait
Waiting that experiment <exp_id> gets in state Running
"Running"
$ iotlab-experiment wait -i <exp_id> # if you have several experiments running on the testbed
```

It can also happen that your experiment doesn't start immediately with ASAP mode. For example, if the nodes you request with a physical submission are not available because an experiment is running using these nodes, the scheduler will accept your submission and schedule it automatically at the end of this experiment. In this case the experiment will be in a `Waiting` state. It is therefore possible to add a timeout (eg. seconds) to the command in order not to wait indefinitely for your experiment to start. You can also use an option to cancel your experiment if the timeout is reached

``` bash
iotlab-experiment wait --timeout 30
iotlab-experiment wait --timeout 30 --cancel-on-timeout
```

##### Get experiment nodes list
``` bash
$ iotlab-experiment get -n
$ iotlab-experiment get -n -i <exp_id> # if you have several experiments running on the testbed
```

##### Get experiment nodes deployment result

Get an experiment nodes deployment result with `succes=0 and error=1`. It's important to check the result before interact with a node as it can be considered unusable in case of error return.<br><br>
``` bash
$ iotlab-experiment get -d
{
    "0": [
        "m3-1.grenoble.iot-lab.info"
    ],
    "1": [
        "m3-2.grenoble.iot-lab.info"
    ]
}
$ iotlab-experiment get -d -i <exp_id> # if you have several experiments running on the testbed
```

##### Stop experiment

``` bash
$ iotlab-experiment stop
$ iotlab-experiment stop -i <exp_id> # if you have several experiments running on the testbed
```

##### Save and replay an experiment

An experiment can be described in one file, a recipe, kept with your code in your repository and submitted again with the same nodes, firmwares, profiles and scripts.

**Recipes (CLI tools 3.5.0 or later, next version)**

A recipe is a YAML (or JSON) file. PyYAML is installed with the CLI tools. A full example, an experiment on 10 M3 nodes chosen by the testbed in Grenoble plus 2 mobile ones in Lille, and two A8 nodes of Saclay that boot your own Linux image:
``` yaml
# recipes/rpl.yml
name: rpl-convergence
duration: 30                 # minutes
start: 1893456000            # optional: epoch Linux date, as soon as possible without it
nodes:
  - alias: 10                # 10 nodes chosen by the testbed: entry 1
    archi: m3:at86rf231
    site: grenoble
  - alias: 2                 # entry 2
    archi: m3:at86rf231
    site: lille
    mobile: true
firmwares:
  - file: build/rpl-node.elf # relative to the recipe file
    nodes: [1]
  - file: build/rpl-root.elf
    nodes: [2]
profiles:
  - name: consumption        # a profile of your account, see iotlab-profile
    nodes: [1, 2]
scripts:
  - file: scripts/collect.sh # run on the SSH frontend of the site
    config: scripts/collect.conf
    sites: [grenoble]
```
A physical experiment names its nodes with `site`, `archi` and `ids` instead, as `-l grenoble,m3,1-5` of `submit`:
``` yaml
name: physical-example
duration: 20
nodes:
  - site: grenoble           # entry 1: m3-1 to m3-5
    archi: m3
    ids: 1-5
  - site: saclay             # entry 2: a8-1 and a8-3
    archi: a8
    ids: 1+3
firmwares:
  - file: tutorial.elf
    nodes: [1]
images:
  - image: docker.io/<you>/my-image:1
    nodes: [2]
```

The fields of a recipe (`duration` and `nodes` are required):

| Field | Content |
|---|---|
| `name` | experiment name: letters, digits, `_` and `-` |
| `duration` | duration in minutes |
| `start` | start date, epoch Linux date; as soon as possible without it |
| `nodes` | entries of nodes, numbered from 1: `site`, `archi` (`m3`, `a8`...) and `ids` (`3`, `1-5+8`) for a physical experiment; `alias` (a number of nodes), `archi` (`m3:at86rf231`), `site` and optional `mobile` for nodes chosen by the testbed. One kind or the other in a recipe |
| `firmwares` | `file` flashed on `nodes` |
| `profiles` | monitoring profile `name` of your account set on `nodes` |
| `images` | Linux `image` booted by open Linux `nodes` (`image=` of `submit`, see [Linux]({{ site.baseurl }}{% link docs/os/linux.md %})) |
| `scripts` | script `file`, optional `config` file, run on the SSH frontend of `sites` (`-s` of `submit`); `sites` must not be empty in a recipe (the testbed reads an empty list as all the sites of the experiment) |
| `associations` | other associations: `kind`, `value` and `nodes` or `sites`, e.g. `{kind: mobility, value: circuit, nodes: [1]}`; the testbed keeps them as sent, only `image` (the `images` field) acts today |

The `nodes` of an association are entry numbers (`[1, 2]`), or in a physical experiment `site,archi,ids` (`"grenoble,m3,1-2"`) or node hostnames. A node gets one firmware, one profile and one image at most, a site one script. Files are relative to the recipe file, and can be in sub directories.

`submit` with `--print-yaml` prints the recipe of an experiment instead of submitting it (it overrides `--format` and `--jmespath`). The files are written as given to `submit`, relative to the current directory, and `load` reads them relative to the recipe file: save the recipe in the current directory, or fix the paths when you move it:
``` bash
$ iotlab-experiment submit -n test -d 20 -l grenoble,m3,1-5,build/tutorial.elf,consumption --print-yaml > test.yml
$ cat test.yml
name: test
duration: 20
nodes:
- site: grenoble
  archi: m3
  ids: 1-5
firmwares:
- file: build/tutorial.elf
  nodes: [1]
profiles:
- name: consumption
  nodes: [1]
$ iotlab-experiment load -f test.yml # build/tutorial.elf
```

`load` submits the experiment of a recipe; `-l` gives the path of a file that is elsewhere, it replaces the file with the same name (one `-l` per file):
``` bash
$ iotlab-experiment load -f recipes/rpl.yml # recipes/build/rpl-node.elf...
$ iotlab-experiment load -f recipes/rpl.yml -l /tmp/rpl-node.elf
$ iotlab-experiment load -f recipes/rpl.yml -l /tmp/rpl-node.elf,/tmp/rpl-root.elf # also accepted
```

`check` checks a recipe and its files without submitting it (no request to the testbed). Each error gives the field and the problem, and `check` exits with status 2, so it can run in a CI job. `load` runs the same checks before submitting:
``` bash
$ iotlab-experiment check -f recipes/rpl.yml
{
    "file": "recipes/rpl.yml",
    "files": {
        "build/rpl-node.elf": "recipes/build/rpl-node.elf",
        ...
    },
    "valid": true
}
$ iotlab-experiment check -f recipes/bad.yml
usage: iotlab-experiment [-h] [-u USERNAME] [-p PASSWORD] [-v]
...
iotlab-experiment: error: recipes/bad.yml: invalid experiment description:
  name: 'rpl convergence' is invalid, letters, digits, '_' and '-' only
  nodes[0].archi: 'm3' is invalid, archi:radio, e.g. m3:at86rf231
$ iotlab-experiment check -f recipes/bad2.yml
...
iotlab-experiment: error: recipes/bad2.yml: invalid experiment description:
  firmwares[0].nodes[1]: no entry 3 in nodes (1 to 2)
```

Recipes follow a JSON schema, [experiment-recipe.schema.json](https://github.com/iot-lab/cli-tools/blob/master/iotlabcli/schemas/experiment-recipe.schema.json), installed with the CLI tools. Editors that know JSON schema (VS Code, JetBrains) check a recipe once the schema is mapped to your recipe files in their settings (`yaml.schemas` or `json.schemas` in VS Code); a recipe accepts only the fields above, not a `$schema` field.

**The API description (advanced)**

The description of an experiment that the CLI tools send to the testbed can also be saved and loaded; it is the only form before CLI tools 3.5.0. `submit` with `-p` (`--print`, `--print-json` from 3.5.0) prints it:
``` bash
$ iotlab-experiment submit -n test -d 20 -l grenoble,m3,1-5,tutorial.elf,consumption -p > test.json
$ iotlab-experiment load -f test.json
$ iotlab-experiment load -f test.json -l ../build/tutorial.elf
```
``` json
{
    "associations": null,
    "duration": 20,
    "firmwareassociations": [
        {
            "firmwarename": "tutorial.elf",
            "nodes": [
                "m3-1.grenoble.iot-lab.info",
                "m3-2.grenoble.iot-lab.info",
                "m3-3.grenoble.iot-lab.info",
                "m3-4.grenoble.iot-lab.info",
                "m3-5.grenoble.iot-lab.info"
            ]
        }
    ],
    "mobilities": null,
    "name": "test",
    "nodes": [
        "m3-1.grenoble.iot-lab.info",
        "m3-2.grenoble.iot-lab.info",
        "m3-3.grenoble.iot-lab.info",
        "m3-4.grenoble.iot-lab.info",
        "m3-5.grenoble.iot-lab.info"
    ],
    "profileassociations": [
        {
            "nodes": [
                "m3-1.grenoble.iot-lab.info",
                "m3-2.grenoble.iot-lab.info",
                "m3-3.grenoble.iot-lab.info",
                "m3-4.grenoble.iot-lab.info",
                "m3-5.grenoble.iot-lab.info"
            ],
            "profilename": "consumption"
        }
    ],
    "profiles": null,
    "reservation": null,
    "siteassociations": null,
    "type": "physical"
}
```

Its fields (`duration`, `type` and `nodes` are required, the others may be absent or `null`):

| Field | Content |
|---|---|
| `name` | experiment name: letters, digits, `_` and `-` |
| `duration` | duration in minutes |
| `reservation` | start date, epoch Linux date; `null` for as soon as possible |
| `type` | `physical` or `alias` |
| `nodes` | `physical`: node hostnames, e.g. `m3-1.grenoble.iot-lab.info`; `alias`: selections `{"alias": "1", "nbnodes": 10, "properties": {"archi": "m3:at86rf231", "site": "grenoble", "mobile": false}}` |
| `firmwareassociations` | `[{"firmwarename": "tutorial.elf", "nodes": [...]}]`: the firmware flashed on the nodes; `nodes` are hostnames, or alias numbers (`"1"`) in an alias experiment |
| `profileassociations` | `[{"profilename": "consumption", "nodes": [...]}]`: a monitoring profile of your account set on the nodes |
| `associations` | other node associations by kind, e.g. `{"image": [{"imagename": "docker.io/<you>/my-image:1", "nodes": [...]}]}` for `image=` |
| `siteassociations` | `{"script": [{"scriptname": "script.sh", "sites": ["grenoble"]}], "scriptconfig": [{"scriptconfigname": "config", "sites": ["grenoble"]}]}`: scripts run on the SSH frontend of the sites |
| `profiles` | profiles given inline by the testbed in the archive of an experiment |
| `mobilities` | not used |

A node appears in one firmware association at most, one profile association at most, and only nodes of `nodes` can be associated. Its schema is [experiment.schema.json](https://github.com/iot-lab/cli-tools/blob/master/iotlabcli/schemas/experiment.schema.json). `load` and `check` tell the two forms apart by the `type` field of the API description.

Up to CLI tools 3.4.0, `load` reads the firmwares and the scripts in the current directory. From 3.5.0, they are relative to the description file, as in a recipe (nothing changes when the file is in the current directory), and the description is checked before it is submitted.

The archive of a past experiment holds its API description and its firmwares, ready for `load`:
``` bash
$ iotlab-experiment get -i <exp_id> -a
$ tar -xzvf <exp_id>.tar.gz
$ cd <exp_id>
$ iotlab-experiment load -f <exp_id>.json
```

**Reload**

`reload` submits a past experiment again, from the testbed, with the same duration or a new one (`-d`, minutes) and as soon as possible or at a given date (`-r`, epoch Linux date):
``` bash
$ iotlab-experiment reload -i <exp_id>
$ iotlab-experiment reload -i <exp_id> -d 30
```

### Node command

##### Flash firmware

``` bash
$ iotlab-node --flash firmware.elf # flash the firmware on all nodes of the experiment
$ iotlab-node -i <exp_id> --flash firmware.elf # if you have several experiments running on the testbed
$ iotlab-node --flash firmware.elf -l grenoble,m3,1+10 # flash the firmware on the nodes m3-{1,10}.grenoble.iot-lab.info
$ iotlab-node --flash firmware.elf -e grenoble,m3,1 # flash the firmware on all nodes of the experiment except m3-1.grenoble.iot-lab.info
$ iotlab-node --flash-idle # flash an idle firmware (default testbed firmware)
```

##### Start/Stop/Reset

``` bash
$ iotlab-node --stop # stop all nodes of the experiment
$ iotlab-node --start -l grenoble,m3,1+10 # start nodes m3-{1,10}.grenoble.iot-lab.info
$ iotlab-node --reset -e grenoble,m3,1 # reset all nodes of the experiment except m3-1.grenoble.iot-lab.info
```

##### Debugger

``` bash
$ iotlab-node --debug-start # start the debugger on all nodes of the experiment
$ iotlab-node --debug-stop -l grenoble,m3,1+10 # stop the debugger on the nodes m3-{1,10}.grenoble.iot-lab.info
```

##### Update monitoring configuration

``` bash
$ iotlab-node --update-profile profile_name # update monitoring configuration on all nodes of the experiment
$ iotlab-node --update-profile profile_name -l grenoble,m3,1+10 # update monitoring configuration on the nodes m3-{1,10}.grenoble.iot-lab.info
$ iotlab-node --profile-reset # reset monitoring configuration on all nodes of the experiment
```

### Profile command

##### Get monitoring profiles list

``` bash
$ iotlab-profile get -l
```

##### Add monitoring profile

``` bash
$ iotlab-profile addm3 -n profile_consumption -p dc -current -voltage -cpower -period 8244 -avg 4 # monitoring power consumption
$ iotlab-profile addm3 -n profile_rssi -rssi -channels 11 12 -num 10 -rperiod 100 # monitoring radio RSSI
$ iotlab-profile addm3 -n profile_sniffer -sniffer -channels 11 # monitoring radio sniffer
$ iotlab-profile addm3 -n profile_live -current -period 8244 -avg 4 -outputs jsonl streaming -stream-period 100 # JSON lines files and streaming
$ iotlab-profile addm3 -n profile_events -current -period 8244 -avg 4 -gpios gpio1 # GPIO events
```

See [monitoring outputs]({{ site.baseurl }}{% link docs/tools/monitoring-outputs.md %}) and [GPIO events]({{ site.baseurl }}{% link docs/tools/gpio-events.md %}). `-streams` selects the streamed measures.

##### Delete monitoring profile

``` bash
$ iotlab-profile del -n profile_name
```

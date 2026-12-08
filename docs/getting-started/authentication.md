---
title: Authentication
group: getting-started
description: How the web portal, the CLI tools and your scripts authenticate to the IoT-LAB REST API, with personal tokens with the rights you choose, the session of the web portal, and your password.
---

## Overview

The REST API accepts three kinds of credentials:

* a **personal token**: created by you, in the web portal or with `iotlab-auth`, for the CLI tools and your scripts. It carries only the rights (scopes) you choose, has an expiry, and can be revoked at any time without changing your password;
* the **session of the web portal**: opened when you log in to the [web portal](https://www.iot-lab.info/testbed/), kept in a cookie;
* your **login and password** (HTTP Basic), as before the tokens: still accepted during the transition, see [HTTP Basic](#http-basic).

A token is a secret, as your password: never publish it (in a Git repository, a notebook, a CI log) and revoke it as soon as it may have leaked.

## Personal tokens

### From the web portal

Once logged in to the web portal, open your account (the Account icon <i class="fas fa-user"></i> on the right), then the **Access tokens** tab. Give the token a name (the machine or the script that will use it), choose its scopes and its expiry, then create it.

The value of the token is shown only once: copy it right away. Use it with the CLI tools (`iotlab-auth --token`, see below) or send it in the `Authorization` header of your requests:

```bash
$ curl -H "Authorization: Bearer $TOKEN" https://www.iot-lab.info/api/user
```

The same tab lists your tokens, with their scopes, creation date, expiry and the date they were last used, and revokes them.

### With iotlab-auth

With the CLI tools (iotlabcli 3.5.0 and later), `iotlab-auth` asks your password once, creates a personal token and stores it in the file `~/.iotlabrc` instead of the password:

```bash
$ iotlab-auth -u <login>
$ iotlab-auth -u <login> --name ci --scopes read,experiments --expires 30d
```

The default name is the name of the machine (`frontend <site>` on an SSH frontend), the default scopes are the default set below and the default expiry is 1 year. To store a token created in the web portal instead (asked without echo, or read from the standard input with `-`):

```bash
$ iotlab-auth --token
$ echo "$TOKEN" | iotlab-auth --token -
```

The `IOTLAB_TOKEN` environment variable, when set, overrides `~/.iotlabrc`: handy in a CI job. The other options of `iotlab-auth` are described in the [CLI documentation]({{ '/docs/tools/cli' | relative_url }}#auth-command).

## Scopes

A scope is a right of the token on the API:

| Scope | Right |
|---|---|
| `read` | read the experiments, the nodes and your account |
| `experiments` | submit, stop and manage your experiments |
| `profiles` | manage your monitoring profiles |
| `firmwares` | manage your firmwares |
| `streaming` | stream the measures |
| `destinations` | manage your streaming destinations |
| `ssh-keys:add` | add SSH keys to your account |
| `admin` | administration of the testbed |

* **Default set**: `read`, `experiments`, `profiles`, `firmwares` and `streaming`, enough for the experiments.
* **On request**: `destinations` (a token with it can send your measures to any endpoint) and `ssh-keys:add` (a token with it can give an SSH key access to your account). Add them only to the tokens that need them.
* **Never in a token**: the changes of your account (password, email, deletion) and the management of the tokens. They need the web portal session or your password, so a stolen token can neither lock you out nor create its successor.
* `admin`: for the administrators of the testbed only, never in the default set.

## Expiry and revocation

A token expires after 7 days, 30 days, 90 days, 1 year (the default), at the end of a date you choose, or never. A token that never expires stays valid until you revoke it: revoke it by hand when it is no longer used. The CLI tools warn you when the stored token expires within 30 days.

Revoke a token:

* in the **Access tokens** tab of your account in the web portal;
* with `iotlab-auth --revoke <id>` (the ids are listed by `iotlab-auth --list-tokens`; both ask your password);
* with `iotlab-auth --logout`, which revokes the stored token and removes `~/.iotlabrc`.

On an SSH frontend, your home directory is shared with your own open Linux nodes only: a token stored there by `iotlab-auth` is named after the frontend, carries the default scopes, and can be revoked alone.

## Web portal session

When you log in to the web portal, the API opens a session kept in a cookie (`HttpOnly`, `Secure`, `SameSite=Strict`: the scripts of the pages cannot read it, and other web sites cannot use it). The session ends after 30 days without a visit (each visit extends it) and lasts 1 year at most: then the portal asks your password again. The logout of the portal ends it.

## Password change and reset

A change of your password (in your account, or with a [password reset]({{ '/docs/getting-started/user-account' | relative_url }}#forgotten-password)) revokes all your personal tokens and all your web portal sessions: log in again, and create new tokens (`iotlab-auth -u <login>` on each computer and SSH frontend where you use the CLI tools).

## HTTP Basic

HTTP Basic authentication with your login and password is still accepted on every route of the API, as before: older versions of the CLI tools and your existing scripts keep working. It will stay accepted for 12 months after the release of the tokens; the end will be announced on the users mailing list. Move your scripts to personal tokens: a token in the password field of HTTP Basic (`login:token`) is accepted too, for the clients that only know a login and a password.

The CLI tools fall back to the previous behaviour on an API without tokens: `iotlab-auth -u <login>` then stores your password, as before.

# WODA.2023

## Assumptions
You have Windows, Mac or Linux.
You already installed:
* Git
* Docker
* Bash (e.g. Git-Bash on Windows)
* SSH (e.g. Git-Bash on Windows)
* Visual Studio Code -> recommended extensions: WSL, Remote Development (=Dev Containers+Remote SSH+Remote Explorer), Bash IDE, GitLens

And the commands are in the ```PATH```.

* You know where your ssh keys are (ideally they are in your {homedir}/.ssh)
* You have a working Github.com account with your ssh public key added
* You have a working bitbucket.org account with your ssh public key added
  (Git over SSH to Bitbucket uses the host `ssh.bitbucket.org` since November 2026; `donges/once` 0.19 and later handle that)

## Install
```
git clone git@github.com:Cerulean-Circle-GmbH/WODA.2023.git
cd WODA.2023
./up
```

The first starting might take a while to install everything. Do not "detach" at the first time!

## Docker image

WODA.2023 runs the ONCE server image **`donges/once`** from Docker Hub
(https://hub.docker.com/r/donges/once/tags, `linux/amd64` and `linux/arm64`).

| Tag | Use it for |
|---|---|
| `latest` (default) | normal work |
| `next` | release candidate — test a new image before it becomes `latest` |
| `<version>-dev`, e.g. `0.19-dev` | a specific build |

The image is chosen per configuration (`_config.<name>/`):

* **New configuration:** `./up <name>` asks for the *Docker image*; the default is `donges/once:latest`,
  or whatever `DOCKER_IMAGE` is set to:
  ```
  DOCKER_IMAGE=donges/once:next ./up next     # a separate "next" config, leaves "once" untouched
  ```
* **Existing configuration:** edit `DOCKER_IMAGE=` in `_config.<name>/.env`, then `./up <name>`
  (`up` always pulls the image first).
* Back to normal: `./down next` and keep using `./up` (config `once`, `latest`).

The image is **built and published by the MIMS project** (repository
[Cerulean-Circle-GmbH/MIMS](https://github.com/Cerulean-Circle-GmbH/MIMS), `Tutorial.md` →
*Docker image `donges/once`*). In short: a merge to MIMS `dev` builds both platforms and
updates `next`; after it has been tested here, MIMS promotes it to `latest`.
If an installation inside the container fails (e.g. a clone from Bitbucket), the fix belongs
in oosh (`Cerulean-Circle-GmbH/once.sh`, branch `main`) and reaches WODA.2023 with the next image.

## EAMD.ucp branch

On a **new installation** oosh inside the container clones EAMD.ucp (Bitbucket) and checks out
the branch given by **`ONCE_BRANCH`** — default **`dev/WODA245`**.

* `./up <name>` asks for the *EAMD.ucp branch* when it creates the configuration, or preset it:
  ```
  ONCE_BRANCH=dev/WODA245-v2 ./up v2
  ```
* It is stored as `ONCE_BRANCH=` in `_config.<name>/.env` and passed into the container as environment variable.
* An **existing** installation keeps its branch (saved by oosh in the scenario's `.once`); to switch,
  check out the branch in `_var_dev/EAMD.ucp` or start with a fresh `_var_dev`.
* Needs oosh with `ONCE_BRANCH` support (`once.sh` PR #19); older oosh ignores it.

## Commands

The following commands work:
* ```up```    : Builds, (re)creates, starts, and attaches to containers for a service.
* ```start``` : Starts existing containers for a service
* ```stop```  : Stops running containers without removing them
* ```down```  : Stops containers and removes containers, networks, volumes, and images created by up.

Each command can also be used with: ```woda <cmd>```.

Call ```woda -h``` for help.

## Login to the container

### With Docker directly

```
docker exec -it once-once.sh_container /bin/bash
```

### With ssh
Now open another shell (e.g. in WSL on Windows or native on Mac or Linux) and call:

```
ssh -o "StrictHostKeyChecking no" root@localhost -p 8022
# password is: once
```

*Remark:*
Even with "StrictHostKeyChecking no" the fingerprint of the last running container after recreation of the container might need to be removed from your ```~/.ssh/known_hosts``` before login. You need this if you see:
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

You are logged in now.

## Connect with VS Code
* Start VS Code
* Click bottom left “><“ (“Open a remote Window”)
* Type “Attach" and Click "Attach to Running Container..." (Install the Extension “Dev Containers” before. See Install on Windows 10 | Recommended extensions )
* Select /once.sh_container
* Now you are inside the container
* Open a shell with “Terminal”→”New Terminal”
* Open the folder /var/dev/EAMD.ucp/

## Run and test server
Call:

```
once restart
```
Test now with

* http://localhost:8080
* https://localhost:8443

## Install SSHFS for Browser Debugging on Windows with a volume

Install SSHFS to mount the filesystem of the container locally where your browser hase access.

```
winget install WinFsp.WinFsp
winget install SSHFS-Win.SSHFS-Win
```

Start the container and test ssh access

```
ssh -o "StrictHostKeyChecking no" root@localhost -p 8022
# password is: once
```
In an explorer goto to:

```
\\sshfs.r\root@localhost!8022\var\dev
```
And finally map it to U:
```
net use U: \\sshfs.r\root@localhost!8022\var\dev
```

****
# What will happen during startup?
Initially depending on the system the correct ```docker-compose.yml``` file is created. You can later adapt it. You can also just delete it. It will be recreated at the next start.

## Policy for your user configuration (git and ssh)
The git (```.gitconfig```) and ssh configuration (```.ssh/id_rsa*```) inside the container needs to be imported from your host. This will be done in the following order
* If there is configuration in WODA.2023/_myhome I take
* If there is configuration in $HOME resp. %USERPROFILE% I take
* If not I create it in WODA.2023/_myhome

If you didn’t have all the files (.ssh…, .gitconfig…) before the first start (=creation of the container) you can delete the container (or ```down.sh```) and recreate it with the same command.

Attention: All changes in the file system are gone, except in /var/dev because it is in your volume or your host.

# Policy for the location of the EAMD.ucp code
The source code for EAMD.ucp is stored either in a docker volume (necessary on Windows!) or on your local system. If the repository doesn't exist at startup, it will be downloaded.

On Mac and Linux you can also choose a local directory. It will search at the following positions:
* ```WODA.2023/_var_dev```
* ```/var/dev```

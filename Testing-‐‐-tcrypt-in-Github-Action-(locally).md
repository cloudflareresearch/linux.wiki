**Goal:** Running tcrypt as a Github Action but locally.

**Why:** Helps to iterate locally on changes before submitting a Pull Request 

## Pre-requisites

1. Read the [Testing ‐‐ tcrypt in Github Action (remotely)](https://github.com/cloudflareresearch/linux/wiki/Testing-%E2%80%90%E2%80%90-tcrypt-in-Github-Action-(remotely)) page first.
1. Install `act` tool, which allows to run a Github action locally.
1. Similar execution as in the cloud, but some minor issues need to be addressed.

### Act 

The [act tool](https://github.com/nektos/act#installation) uses docker to perform the CI execution locally.

1. Install act shown in the [readme](https://github.com/nektos/act#installation).
I opted for install the binary provided: See manual installation at https://github.com/nektos/act#manual-download
1. Install docker: https://docs.docker.com/engine/install/
1. Test act is working, go to the root of the Linux project and run 

```sh
$ act -l 
Stage  Job ID  Job name  Workflow name  Workflow file            Events                        
0      tcrypt  tcrypt    Linux          crypto-test-harness.yml  pull_request,workflow_dispatch
```
The job ID will be used later.

## Invoking Act

The main command is the following

```sh
$ act -j tcrypt -P ubuntu-22.04=catthehacker/ubuntu:act-22.04 --artifact-server-path ./zeta
```
the options are as follow:
- `-j tcrypt`: This chooses the job ID to run.
- `-P <XXX>/<YYY>`: Replaces the image of XXX (ubuntu-22) with the image called YYY (here we use the `catthehacker/ubuntu:act-22.04` image according to [act documentation](https://nektosact.com/usage/runners.html).
- `--artifact-server-path <path>`: Indicates which path is used to drop the artifacts generated, i.e., the output of running tcrypt. It could be any temporal path.

**Execution:**
The first time it will take long time, since it requires to download the docker image.

Then, it always compiles the kernel. Depending on the number of cores this can run faster (we always set `make -j<numprocs>`).

The output of act should be similar to what the Github action does in the cloud. The file that is produced as an artifact is saved in the path indicated. Note that the file could be GZIP compressed.

## Known Issues

#### Docker Image
The `catthehacker/ubuntu:act-22.04` image does not have the basic compiling tools (flex, bison, etc.) required by the kernel, so the github workflow starts by installing them. No issue so far, unless the kernel requires a different tool in the future.

#### Issue with /dev/shm
Since behind the scenes everything is running in docker, the linux image didn't run ok and reported: `/dev/shm is mounted with noexec`.
One solution is to tell docker to mount an specific file tmpfs filesystem with the right permissions.

```sh
$ sudo mkdir /mnt/dockershm
$ sudo mount -t tmpfs -o size=1G tmpfs /mnt/dockershm
```
Thus, one can tell to docker to mount the volume for /dev/shm, which is usually done as 
```sh
// this is an example of how to invoke docker, see below
docker -v /mnt/dockershm:/dev/shm
```
Since act is the one calling docker, we need to pass this option to act as follows"
```sh
$ act --container-options "-v /mnt/dockershm:/dev/shm" <PLUS THE OTHER OPTIONS LISTED ABOVE>
```

If you are really curious, the full explanation of this error is at [link](https://unix.stackexchange.com/questions/670362/mounting-dev-shm-with-noexec).




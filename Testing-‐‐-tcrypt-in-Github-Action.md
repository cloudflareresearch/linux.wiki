
**Goal:** Run tcrypt in Github Actions (CI).

## Intro to UML

The [User Mode Linux (UML)](https://docs.kernel.org/virt/uml/user_mode_linux_howto_v2.html) is a compilation mode of the kernel that allows to run a Linux image just as another user program.

The strategy to run tcrypt testing suite is as follows:
1. Compile the kernel setting ARCH=UML.
1. Create an initramfs image, which contains an `init` script that is the first program Linux executes by default.
1. Populate init with calls to `modprobe tcrypt <params>`. This will run test and benchmarks.
1. Dump results to a file.

### Limitations

There are, however, some limitations when using UML.
- Since UML is activated as an ARCH type, it can only execute kernel code that is **not** architecture-specific. For example, AES is implemented with generic code, but with ARCH=x64 it also enables the implementation with AES-NI instructions. 
 So, under UML we can only run modules with generic implementations.

- Getting cycles (`sec=0` or default) is not allowed. The current setup does not forward the cycle counter from "kernel" space to user space. So, we need to pass, for example `sec=2`, to report timings using opers/sec. This may be an advantage to run more iterations of the algorithm and get more measurement stability. 


## Setting up a Github Workflow

There is a workflow under [`.github/workflows/crypto-test-harness.yml`](https://github.com/cloudflareresearch/linux/blob/cf-zeta/.github/workflows/crypto-test-harness.yml) which runs the steps mentioned above.
The job activates for every new pull request targeting the `cf-zeta` branch.

The job runs on an Ubuntu image, and produces the output file as a [Github Artifact](https://docs.github.com/en/rest/actions/artifacts?apiVersion=2022-11-28), that can be downloaded for further examination.

In this step, we are interested more in executing the kernel tests for algorithms. The timings reported may suffer alterations as the Github runner could start/stop and reallocate CPU resources for the job. However, timings should be congruent to what is observed locally.





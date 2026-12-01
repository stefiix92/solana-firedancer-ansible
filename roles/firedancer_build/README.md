# firedancer_build

Builds a Firedancer release from source and points `/usr/local/bin/firedancer` at it.
Tag: `build`.

The source is checked out to `/opt/firedancer/src` and built with `make firedancer`. The binary is
installed as `/opt/firedancer/bin/firedancer-<version>`. If that file exists, the build is
skipped. The build log is `/var/log/firedancer-build.log`; on failure its last 50 lines are in the
task result.

| Variable                   | Default                                       | Purpose |
|----------------------------|-----------------------------------------------|---------|
| `firedancer_build_version` | `v26.11.1`                                    | release tag |
| `firedancer_build_repo`    | `https://github.com/firedancer-io/firedancer.git` | source repository |

Switching versions only moves the symlink. The running validator keeps its binary until it is
restarted, which the role never does. Old binaries stay, so going back is the same symlink switch.

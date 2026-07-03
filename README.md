# mini-docker

A Linux container in two bash scripts — namespaces + `pivot_root` + a cgroup
memory/pids limit, no Docker daemon required.

## Usage

```sh
./pre-flight.sh                          # checks your machine, downloads a rootfs
./mini-docker.sh run ~/.mini-docker/rootfs /bin/sh
```

- `pre-flight.sh` — checks your kernel, required binaries, and namespace/cgroup
  support, then downloads and caches a minimal Alpine root filesystem at
  `~/.mini-docker/rootfs`. Safe to re-run any time.
- `mini-docker.sh` — the container runtime itself:
  ```sh
  mini-docker run <rootfs-dir> <cmd> [args...]
  mini-docker ps
  mini-docker kill
  ```

## Requirements

Linux, kernel >= 5.10, `util-linux` (`unshare`, `mount`, `pivot_root`),
`systemd` (optional — for cgroup limits; falls back gracefully without it).
`pre-flight.sh` tells you exactly what's missing.

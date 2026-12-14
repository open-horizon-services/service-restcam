# service-restcam

![license](https://img.shields.io/github/license/open-horizon-services/service-restcam)
![architecture](https://img.shields.io/badge/architecture-arm64,_amd64,_arm-green)
![Contributors](https://img.shields.io/github/contributors/open-horizon-services/service-restcam)
![version](https://img.shields.io/badge/version-1.1.0-blue.svg)

## Description

A basic REST camera service. The container (`start.sh` → `socat` →
`cam.sh`) uses the `fswebcam` utility to capture an image from a local
Video-4-Linux-v2 (V4L2) camera and serves it over HTTP on port 80. If
camera access fails, a static fallback image (`mock.jpg`) is served
instead. `fswebcam` is slow — often several seconds per image.

## Prerequisites

- Docker, and a V4L2 camera (default device `/dev/video0`, bind-mounted
  into the container by the Makefile).
- Optional, to build/publish/run through Open Horizon: a management hub,
  the `hzn` CLI, and `HZN_ORG_ID` set (see `publish-service`,
  `publish-pattern`, `agent-run` below). Local build/run does not require
  them.

## Installation

```shell
git clone https://github.com/open-horizon-services/service-restcam.git
cd service-restcam
export DOCKER_HUB_ID=<your Docker Hub id>   # defaults to "ibmosquito" in the Makefile
make build                                  # builds Dockerfile.$(ARCH) for amd64, arm, or arm64
```

## Usage

```shell
make run      # start container `restcam` on cam-net, host loopback 127.0.0.1:8888 -> container :80
make test     # curl http://localhost:8888/ > ./test.jpg
make timetest # retrieve 10 images back-to-back
make stop     # remove the running container
make clean    # remove container, image, and the cam-net network
make dev      # run interactively with this directory mounted at /outside
make publish-service   # hzn exchange service publish (service.json)
make publish-pattern   # hzn exchange pattern publish (pattern.json)
make agent-run         # hzn register --pattern "$HZN_ORG_ID/pattern-restcam"
make agent-stop        # hzn unregister -f
```

Other containers on the `cam-net` bridge network can reach the camera at
`http://restcam/` (container port 80) — e.g. the CPU-only YOLO service's
`/detect?url=http://restcam` example.

## Advanced Details

Camera capture is configured with environment variables (defaults in
`cam.sh` / `service.json` userInput):

| Variable | Meaning | Default |
| --- | --- | --- |
| `CAM_DEVICE` | `fswebcam` device/source | `V4L2:/dev/video0` |
| `CAM_DELAY_SEC` | delay after device init, seconds | `0` |
| `CAM_OUT_WIDTH` | scaled image width | `640` |
| `CAM_OUT_HEIGHT` | scaled image height | `480` |

The Makefile is self-contained: architecture comes from
`hzn architecture` (falling back to `uname -m`), with no external
check/helper files; `check-dockerhubid` is inlined
and fails early if `DOCKER_HUB_ID` is unset. Leave `CONTAINER_CREDS`
blank for open Docker Hub containers.

## License

Apache-2.0 — see [LICENSE](LICENSE).

## Authors

Repository maintainers (see [MAINTAINERS.md](MAINTAINERS.md)):

| Name | GitHub | email |
| --- | --- | --- |
| Troy Fine | t-fine | <troy.fine@ibm.com> |
| John Walicki | johnwalicki | <walicki@us.ibm.com> |

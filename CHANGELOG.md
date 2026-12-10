# Changelog

## 0.5.0

The relay builds against Durchblick 0.6 and works with programs of 0.6 only, whose wire format is that of ROS 2
Lyrical on `rmw_zenoh`.

### Changed

- The wheel depends on `xblick>=0.6,<0.7`, and `xblick-relay --version` prints the relay's version and the Durchblick
  version it was built against (`xblick-relay 0.5.0 xblick 0.6.0`). Durchblick's `xblick relay` reads it and refuses a
  relay of another Durchblick line at its start.
- Requires Durchblick 0.6 (`find_package(xblick 0.6)`). The source, the readers and the relay must all be programs of
  0.6: programs of 0.5 and 0.6 do not exchange data.
- The relay reads the source as a ROS reader of its topic, `/<stream>/image_raw/compressed` or `/<stream>/image_raw`,
  and appears in ROS's graph as a subscription of its node `/xblick/relay_<host>`.
- RVL depth comes from the source's `compressed_depth` form on `/<stream>/image_raw/compressedDepth`. The status
  value `source_transport` then reads `compressed_depth`.
- The readers' want tokens and the info records are own keys below `xblick/<domain>/`. The relay sees the streams
  and readers of its ROS domain only (`--ros-domain`, else `ROS_DOMAIN_ID`, else 0).
- The status goes to ROS's `/diagnostics` instead of `<camera>/diagnostics`. Its `hardware_id` is the camera, not the
  relay's host. The relay's host is in the new value `host`.

## 0.4.1

The wheel decodes with nvJPEG on the GPU by default and needs only the NVIDIA driver for it.

### Changed

- Behaviour change: the wheel decodes JPEG with nvJPEG on GPU 0 into the CUDA ring by default, as the CMake build
  with `XBLICK_RELAY_CUDA` does. Up to 0.4.0 the wheel decoded on the CPU only. Pass `--cpu` for CPU decoding.
- Behaviour change: without `--cpu`, a relay with nvJPEG (the wheel, or the CMake build with `XBLICK_RELAY_CUDA`)
  stops at its start with one line if it cannot decode on the GPU: no NVIDIA driver, no such GPU, or NVIDIA's
  packages missing. Up to 0.4.0 the CMake build decoded on the CPU when the PC had no GPU.
- The wheel depends on NVIDIA's packages `nvidia-nvjpeg-cu12` (12.3.5 or newer) and `nvidia-cuda-runtime-cu12`
  (12.0 or newer), about 9 MB. They are not part of the wheel.

### Added

- The command `xblick-relay` in the wheel, so that `uv tool install xblick-relay` installs a relay.

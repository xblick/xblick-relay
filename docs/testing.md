# Testing

This page states how to run the tests of xblick-relay and what they check.

## What you need

- Durchblick 0.6: its Python environment with its `dev` group, or any environment with `xblick>=0.6,<0.7` and
  pytest,
- Durchblick's C++ build of 0.6, which contains the test camera `xblick-cpp-camera`,
- `zenohd` 1.10,
- for the CUDA cases, a GPU and a relay with nvJPEG: the wheel's program or a CMake build with
  `XBLICK_RELAY_CUDA=ON`. The tests read the relay's `--help`, which names the decoders of the build. They skip the
  CUDA cases for a relay without nvJPEG.

The test camera acts as a source that offers only network transports. The relay therefore relays it on the same
machine.

Each test takes a ROS domain of its own, chosen at random above 100. It sets `ROS_DOMAIN_ID`, which the relay and
the test camera inherit, so tests and other programs on the machine do not see each other's topics. One test uses a Python publisher that reports another host, to act as a source with rings on another PC.

## Run

```bash
XBLICK_CPP_BUILD=$XBLICK_DIR/build XBLICK_RELAY=build/install/bin/xblick-relay \
ZENOHD=<zenohd 1.10> CUDA_VISIBLE_DEVICES=0 $XBLICK_DIR/.venv/bin/python -m pytest tests/test_relay.py
```

pytest skips all tests when `XBLICK_CPP_BUILD`, `XBLICK_RELAY` or `ZENOHD` is missing. Add `-s` to see the
measured delay.

`tests/test_device.py` checks how the relay chooses its decoder at the start. It needs only `XBLICK_RELAY` and any
Python with pytest, no router:

```bash
XBLICK_RELAY=<xblick-relay program> python -m pytest tests/test_device.py
```

For the wheel, `XBLICK_RELAY` is the program in the installed package (`python -c "import xblick_relay;
print(xblick_relay.binary())"`).

## What the tests check

| Test | Checks |
| --- | --- |
| JPEG into the host ring and into the CUDA ring | The relay decodes as well as libjpeg-turbo decodes the same bytes. Frames have the source's header, `seq` and `source`, arrive in order and have no duplicates. The relay's status on `/diagnostics` names the camera in `hardware_id`. |
| The decoder at the start (`tests/test_device.py`) | `--cpu` starts without a GPU. Without `--cpu`, a relay with nvJPEG and no visible GPU stops with one line that names `--cpu`. The wheel's program in a copy outside its environment, without NVIDIA's packages, stops with one line that names the packages, and starts with `--cpu`. |
| PNG, RVL depth and `raw` | The relayed frames equal the source's frames exactly. RVL depth comes from the source's `compressed_depth` form (`image_raw/compressedDepth`). |
| On demand | The relay takes the source only while a reader exists. |
| A reader asks | Without `--stream`, the relay relays a stream from its first reader until `--idle-ms` after its last, and again for a later reader. |
| A reader that comes back | A reader that asks again within `--idle-ms` keeps the stream: the relay does not drop it. |
| Two streams dropped together | The readers of two streams leave together while other programs query the streams' info records. The relay drops both and keeps running, three times in a row, on the CPU and with a CUDA ring. With Durchblick 0.3.64 it dies in the first round. |
| A reader that starts first | It moves to the relay's ring when the relay starts, and back when the relay stops or is killed. It gets every frame once. |
| A camera on another PC | Two PCs on one machine: a camera on a session with another PC id writes rings of its own; the relay and a ring reader run on this PC. The reader takes the relay's ring on the address of this PC, and the camera writes no ring for this PC. |
| A local source with a ring | The relay does not relay it. |
| A second relay on the same PC | It stands back. This also holds for two relays that start together. |
| Start order | A relay that starts before its source finds it later. |
| A source restart | The relay continues after the source restarts. |
| Latency report | The test prints the delay. |

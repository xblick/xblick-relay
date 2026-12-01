# Design

This page explains how the relay learns which streams to relay, how it finds the source of a stream, how it
republishes the frames and which rules keep two publishers of one stream from colliding.

## Terms

The *source* is the original publisher of a stream on another PC. Every publisher answers queries on the own key
`xblick/<domain>/<stream>/info` with an *info record*, which lists the transports that it offers. `<domain>` is the
ROS domain. A relay's record has the field `relayed_from` set to the source's PC id. A source's record has
`relayed_from` null.

The relay is a ROS 2 node on `rmw_zenoh`, as every program of Durchblick 0.6. It sees the streams, readers and
tokens of its own ROS domain only.

## Which streams the relay relays

A subscriber with the transport `auto` holds a Zenoh [liveliness
token](https://docs.rs/zenoh/1.10.1/zenoh/liveliness/index.html) `xblick/<domain>/<stream>/want/<PC id>/<id>` while
the stream has no source with a ring on the subscriber's PC. `<PC id>` is the id of the subscriber's PC, the boot id of
its Linux kernel.

The relay watches the tokens of its own host. It starts to relay a stream when the first token for it appears, and
it stops `--idle-ms` after the last token disappeared. A token also disappears when its reader crashes. A relay that
starts after the readers sees their tokens at once.

The relay also relays the streams named with `--stream`, from its start until it stops.

## Finding the source

The relay queries `xblick/<domain>/<stream>/info` every 5 s. While it has no source, it queries every 1 s. The source is the record
with `relayed_from` null.

The relay takes the source's `compressed` form (JPEG or PNG on `/<stream>/image_raw/compressed`) or its
`compressed_depth` form (RVL depth on `/<stream>/image_raw/compressedDepth`, the topic of image_transport's plugin). A
stream offers one of the two. If the source offers neither, the relay takes `raw`. With `--prefer-raw` it takes `raw`
whenever the source offers it.

The relay reads the source as a ROS reader of the topic (`ros::Subscriber`): it subscribes to the topic's key and its
address `_buf_cpu`, with the type hash as a wildcard, and appears in ROS's graph as a subscription of its node. A
source of another type hash gets one warning line, and its samples are decoded. With `--strict-hash` the reader stops
at such a source, and the relay reports an error in its status at every step until the source changes.

The relay keeps a source for as long as the source exists. If several sources exist, the relay takes the one on the
lowest host id and logs this once. It drops a source only after three rounds of queries without it, or when it must
stand back for another relay. A failed query changes nothing.

A source on the relay's own PC that offers only network transports is relayed too. The tests use this to run on one
machine.

## Republishing

The relay publishes under the stream's own name and offers only the rings of its PC. These are `shm`, and `cuda` if
the relay has a GPU. It never offers `raw`, `compressed`, `compressedDepth` or `camera_info`, because readers receive
those once from the source.

Every relayed frame has the source's header with the capture stamp and the `frame_id`. It also has the source's
attachments `seq` and `source`. Pairing by stamp and pose lookups therefore work on relayed frames exactly as on
the source's frames.

The relay uses two features of Durchblick's C++ publisher for this. `PublisherOptions` has the fields `transports`
and `relayed_from`, and `CameraPublisher::publish(image, Origin)` passes the source's header and attachments on.

## Decoding

| Input | Decoder | Result |
| --- | --- | --- |
| JPEG of `rgb8`, `bgr8` or `mono8`, without `--cpu` | nvJPEG decodes straight into GPU memory. | The relay copies the frame into the CUDA ring. |
| Other codecs: RVL for depth, PNG | Durchblick's CPU decoder | The relay publishes the decoded image. |
| Any codec with `--cpu` | Durchblick's CPU decoder | The relay writes the decoded image into the host ring. |
| `raw` frames | none | The relay copies the frame as it is. |

With a GPU, the host ring receives a frame through one download from the GPU. The relay downloads only while a
reader of the host ring exists.

The relay chooses its decoder once, at its start, from its options alone. Without `--cpu` it opens nvJPEG on GPU 0
or on the GPU of `--cuda-device`. If that fails, it stops with one line before it opens a Zenoh session. It does not
choose the CPU because the PC lacks a GPU: such a relay would offer no CUDA ring, and the readers on the GPU would
upload every frame without a sign of the cause.

The wheel's program links no CUDA library. It opens the module `xblick_relay/lib/libxblick-relay-nvjpeg.so` only when
it decodes with nvJPEG. The module links `libnvjpeg.so.12` and `libcudart.so.12`, and its RPATH names the directories
of NVIDIA's packages relative to itself (`../../nvidia/nvjpeg/lib`, `../../nvidia/cuda_runtime/lib`), as pip and uv
install them into the same `site-packages`. An RPATH, not a RUNPATH, so that a CUDA toolkit on `LD_LIBRARY_PATH` does
not replace them. The program therefore starts with `--cpu` where NVIDIA's packages are missing, and the error
without `--cpu` names the packages.

## On demand

A stream that no reader asks for and that `--stream` does not name costs nothing: the relay has no publisher, no
thread and no query for it.

For a stream that it relays, the relay subscribes to the source only while a reader on its PC takes one of its
rings. It drops the subscription `--idle-ms` after the last reader left. This matters for the streams named with
`--stream`, which the relay offers without a request.

The relay's ring notes go to the addresses of its own PC, `K/_buf_xblick_shm/<PC id>` and `K/_buf_xblick_cuda/<PC id>`
below the key `K` of `/<stream>/image_raw`. Only ring readers on the relay's PC subscribe to these addresses, so the
matching status of the relay's publisher counts the readers of its PC alone.

## Several publishers of one stream

The address of a ring note contains the id of its PC (`K/_buf_xblick_shm/<PC id>`). The rings of a source, of a
relay and of relays on other PCs therefore never meet, and three rules are enough. A source on another PC sees no ring
reader of its own PC on behalf of the relay's PC, so it writes no ring for it.

1. A relay never relays a record that has `relayed_from` set.
2. A relay does not relay a source that has a ring on the relay's own PC. The readers on that PC take that ring.
3. On one PC, only one relay publishes a stream. A lock file (`/dev/shm/xblick-relay.<stream>.lock`) decides.
   A second relay waits for the stream and logs the reason.

A source with rings on its own PC is relayed on every other PC. Relays on several PCs relay the same stream side by
side, each for the readers of its PC.

`xblick list` shows the source of a relayed stream with the note "relayed on <PC id>".

## Status and limits

Version 0.5.0.

Version notes:

- 0.1.0 (2026-11-09) relayed the streams named with `--stream` and required the relay to start before its readers.
- Durchblick 0.3.49 added the publisher options that a relay needs.
- Durchblick 0.3.50 made info queries return every publisher of a stream.
- `blick list` marks a relayed stream from Durchblick 0.3.51 on.
- Durchblick 0.3.59 put the host into the keys of the rings and lets readers change their transport while they run.
- Durchblick 0.3.60 added the readers' tokens.
- Durchblick 0.3.62 added RVL for depth. The relay requires this version.
- 0.2.1 crashed with `std::length_error` (`basic_string::_M_create`) when it dropped a stream while another program
  asked for the stream's info record. The cause is in Durchblick (seen with 0.3.64): the destructor of `CameraPublisher`
  freed the data of the record before it undeclared the info queryable, and a query in between read freed strings.
  With a CUDA ring the gap lasts up to 200 ms. Naming the streams with `--stream` avoided the drop. 0.2.2 adds the
  test that shows it and requires Durchblick 0.3.68, which has the fix.
- 0.3.0 builds against Durchblick 0.4, the 0.3 line with its Python package renamed to `blick`. The relay itself
  is unchanged.
- 0.3.1 adds the Python wheel `blick-relay`. Durchblick 0.4.2 starts it with `blick relay`. The program's
  `--help` names the decoders of its build. The wheel for PyPI is built in manylinux_2_28 with zenoh-c from source
  (`tools/build_wheel.sh`).
- 0.4.0 (2026-11-13) builds against Durchblick 0.5, in which every name in code, on the wire and on disk is `xblick`.
  The relay takes the same names. It works only with programs of Durchblick 0.5. The relay's behaviour is unchanged.

  | What | 0.3.1 | 0.4.0 |
  | --- | --- | --- |
  | Repository | `github.com/xblick/durchblick-relay` | `github.com/xblick/xblick-relay` |
  | Program | `durchblick-relay` | `xblick-relay` |
  | CMake project | `durchblick_relay` | `xblick_relay` |
  | CMake option and compile definition | `DURCHBLICK_RELAY_CUDA` | `XBLICK_RELAY_CUDA` |
  | Core package | `find_package(durchblick 0.4)`, `durchblick::durchblick`, `<durchblick/...>` | `find_package(xblick 0.5)`, `xblick::xblick`, `<xblick/...>` |
  | C++ namespace | `durchblick::relay` | `xblick::relay` |
  | Parameters node | `durchblick/relay_<host>` | `xblick/relay_<host>` |
  | Lock file | `/dev/shm/durchblick-relay.<stream>.lock` | `/dev/shm/xblick-relay.<stream>.lock` |
  | Python distribution | `blick-relay` | `xblick-relay` |
  | Python module | `blick_relay` | `xblick_relay` |
  | Started by | `blick relay` (Durchblick 0.4.2) | `xblick relay` (Durchblick 0.5) |
  | Test environment | `DURCHBLICK_CPP_BUILD`, `DURCHBLICK_RELAY` | `XBLICK_CPP_BUILD`, `XBLICK_RELAY` |

- 0.4.1 decodes with nvJPEG in the wheel, from NVIDIA's pip packages.
- 0.5.0 builds against Durchblick 0.6, whose only wire format is that of ROS 2 Lyrical on `rmw_zenoh`. It works only
  with programs of Durchblick 0.6. The relay's behaviour is unchanged, apart from the RVL form and the status.

  | What | 0.4.1 | 0.5.0 |
  | --- | --- | --- |
  | Core package | `find_package(xblick 0.5)` | `find_package(xblick 0.6)` |
  | Reading the source | a plain Zenoh subscriber on `<stream>/image_raw[/compressed]` | a ROS reader of `/<stream>/image_raw[/compressed]` (`ros::Subscriber`) |
  | RVL depth | `compressed`, on `<stream>/image_raw/compressed` | `compressed_depth`, on `/<stream>/image_raw/compressedDepth` |
  | Want tokens | `<stream>/want/<host>/<id>` | `xblick/<domain>/<stream>/want/<PC id>/<id>` |
  | Info record | `<stream>/info` | `xblick/<domain>/<stream>/info` |
  | Ring notes | `<stream>/image_raw/shm/<host>`, `.../cuda/<host>/<gpu>` | `K/_buf_xblick_shm/<PC id>`, `K/_buf_xblick_cuda/<PC id>` |
  | Status | `<camera>/diagnostics`, `hardware_id` the relay's host | `/diagnostics`, `hardware_id` the camera, value `host` the relay's PC |
  | Parameters node | `xblick/relay_<host>`, our parameter queryables | the ROS node `/xblick/relay_<host>`, its six parameter services |

Open work:

- Rectification per stream on the GPU (`<name>_rect`) for a source that is too slow for it. A Jetson Nano rectifies
  at 1.7 frames per second.
- Point clouds (`PointCloud2` over `raw`).

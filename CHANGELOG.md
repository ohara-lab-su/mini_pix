# CHANGELOG

[![en](https://img.shields.io/badge/lang-en-red.svg)](CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fmini_pix-181717?logo=github)](https://github.com/ohara-lab-su/mini_pix/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/mini_pix/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

## v0.1.12 (2026-12-31)

- Because numerous critical bugs were found in the changes made over the preceding
  24 hours, this release reverts
  the v0.1.11 changes to gRPC client stub generation. Detection
  of imports and existing declarations now uses the v0.1.10 implementation.
  The only differences between `main` just before the [v0.1.11](https://github.com/ohara-lab-su/mini_pix/pull/35)
  update and the [v0.1.12 rollback](https://github.com/ohara-lab-su/mini_pix/pull/36) are the version
  in `pyproject.toml` and the changelogs. The v0.1.11 tag remains in place.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.11 (2026-12-31)

- Use explicit loops to check imports and existing declarations when preparing
  the gRPC client type stubs. The generated declarations are unchanged.
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.10 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.1.9 (2026-12-22)

- Use the Python selected by `python` when running Python files directly.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.1.8 (2026-12-22)

- Exposed the installed distribution version through the package
  `__version__` and `version.py`'s `version()`. Manage the version in
  pyproject.toml.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

- Added a type update entry point for the shared Factory using the existing
  device registration. Run `install-pyi.py` as a module or directly.
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.1.7 - 2026-12-18

### Changed

- Added `device-proxy-factory>=0.0.1` as a required dependency. Include it if
  you manage dependencies separately. Existing `DeviceProxy` calls still work
  the same way.
- Removed `from __future__ import annotations` from the gRPC server and both
  the synchronous and asynchronous clients.

## v0.1.6 - 2026-12-15

### Fixed

- Set the dependency to `grpc-frame>=0.5.11` to exclude older versions that lack
  the `stream_obj` argument and the `StreamCall` RPC used for image transfer.

## v0.1.1 - 2026-10-02

### Fixed

- Fixed lazy imports in `mini_pix.server_grpc`.
    - Importing `mini_pix` on the client still leaves server-only dependencies
      such as PIXet and `pypixet` unloaded.
    - The previous `__getattr__()` implementation exposed a naming conflict
      between the public function `pixet_grpc_server` and the submodule
      `pixet_grpc_server.py`. As a result,
      `from mini_pix.server_grpc import pixet_grpc_server` could return the
      module instead of the function, causing server startup to fail with
      `TypeError: 'module' object is not callable`.
    - The public `pixet_grpc_server` wrapper now loads the server implementation
      only when the server calls `pixet_grpc_server()`. Clients can import the
      API without loading PIXet dependencies.

## v0.1.0 - 2026-10-01

This release established a baseline for MiniPIX hardware control. We verified
operation on a physical detector and redesigned the acquisition workflow from
local control through remote acquisition over gRPC.

### Changed

- During development of v0.0.5, the planned successor to v0.0.4, X-ray tests
  showed that the Python API produced different results from the PIXet Pro GUI.
  We redesigned the detector control code in response.
- Rechecked acquisition using a minimal local implementation of the PIXet Python
  API and integrated the verified implementation into `MiniPixCtrl`.
- Separated the responsibilities of local control, the GUI, the gRPC server,
  and the gRPC client.
- Standardized the Frames and Integral APIs on `acquire_frames()` and
  `acquire_integral()`, respectively.
- Switched Integral acquisition to PIXet's `doSimpleIntegralAcquisition()`,
  removing the need to sum frames in Python.
- Connected the `PX_EVENT_ACQ_FINISHED` callback to gRPC `StreamCall` to
  transfer each frame as it becomes available in Frames mode.
- Separated raw detector data from display processing.
- Removed the need for the PIXet Python API and `pypixet` on client-only systems.

### Fixed

- Confirmed that images acquired through the Python API differed from those
  in the PIXet Pro GUI when the detector-specific calibration and configuration
  failed to load correctly.
- Corrected the setup to load the XML file for detector D08-W0313 from the
  PIXet API's `factory/` directory.
- Deferred loading the server implementation so that importing
  `mini_pix.server_grpc` no longer imports `pypixet` indirectly.

### Added

- Server-side saving in TIFF, HDF5, and PIXet native formats.
- Client-side saving in TIFF and PNG formats.
- Local viewer `view_local.py`.
- Remote gRPC viewer `view_client.py`.
- Frames acquisition example `measure_simple.py`.
- Integral acquisition example `measure_integral.py`.
- `stop()` and APIs for retrieving acquisition status and frame history.
- Synchronous and asynchronous gRPC clients with `DeviceProxy` support.
- Generation and post-processing of gRPC client `.pyi` stubs.

### Verified

- Compared X-ray images from the PIXet Pro GUI and the Python API on a physical
  detector after applying its calibration and configuration.
- Verified communication between a server running PIXet with a MiniPIX
  detector attached and a client on a separate computer.
- Verified that `view_client.py` displayed Frames and Integral images remotely.
- Verified remote Frames acquisition using `measure_simple.py`.
- Verified remote Integral acquisition using `measure_integral.py`.

## v0.0.4

### Added

- Support for Integral acquisition.
- The `simple_int_acq()` method for Integral acquisition.
- Integration of multiple frames into a single frame using the PIXet API's
  `doSimpleIntegralAcquisition()` method.
- The Integral acquisition example `measure_integral.py`.

### Acquisition modes

- `simple_acq()` acquires individual frames, corresponding to `Frames` in PIXet Pro.
- `simple_int_acq()` integrates frames, corresponding to `Integral` in PIXet Pro.

## v0.0.3 - 2026-09-29

### Changed

- Updated the public API to expose `DeviceProxy` directly from
  `mini_pix.server_grpc`.

    - Imported `grpc_frame.DeviceProxy` in `mini_pix.server_grpc`.
    - Added `DeviceProxy` to `__all__`.
    - Enabled `from mini_pix.server_grpc import DeviceProxy`.

- Limited `make_pyi.py` to generating gRPC client stubs.

    - Restricted generation to `sync_pixet_grpc_client.pyi` and
      `async_pixet_grpc_client.pyi`.
    - Excluded the handwritten public API files `__init__.py` and
      `__init__.pyi` from generation.
    - Prevented regeneration of `__init__.py` from overwriting existing public
      API definitions.
    - Added post-processing of generated `.pyi` files to account for the
      client-specific `simple_acq` implementation and helper methods.

## 2026-09-29

### Changed

- Aligned the mode names accepted by `MiniPixCtrl.set_mode_all()` with
  `Detector Settings -> Mode` in the PIXet Pro GUI.
    - `Counting` -> `PX_TPXMODE_MEDIPIX`
    - `Energy` -> `PX_TPXMODE_TOT`
    - `Time` -> `PX_TPXMODE_TIMEPIX`
- Standardized the arguments to `set_mode_all()` on `Counting`, `Energy`, and
  `Time`. Removed `ONEHIT` from the public options because the GUI omits it.
- Updated the `set_mode_all()` docstring and invalid-value error message to
  match the GUI labels.
- Changed the examples to use `ctrl.set_mode_all("Counting")`.

## v0.0.2

### Added

Added MiniPIX gRPC examples under `example/`.

- `example/start_minipix_server.py`

    - Starts the MiniPIX gRPC device server using `pixet_grpc_server`.
    - Supports configuration of the server host, port, automatic connection
      to MiniPIX, and log level.

- `example/measure_pixet.py`

    - Demonstrates minimal asynchronous acquisition with `DeviceProxy`.
    - Creates an asynchronous MiniPIX client with
      `DeviceProxy("mini_pix", ..., async_mode=True)`.
    - Sets the acquisition mode and threshold, then calls `simple_acq()`.

- `example/measure_pixet2.py`

    - Demonstrates asynchronous acquisition using `AsyncPixetGrpcClient` directly.
    - Connects to and disconnects from the gRPC server and sets the acquisition
      mode, threshold, bias voltage, and clock.
    - Retrieves frame data with `simple_acq()` and saves images on the client.
    - Logs connection and acquisition status with `XLogger`.
    - Saves images under `measurement_output/` with timestamped filenames.

## 2026.06.29, v0.0.1, nakada

- Added support for `DeviceProxy` in `grpc_frame`.
- Registered `MiniPixCtrl` with `DeviceProxy` when importing `mini_pix.server_grpc`.
- Moved proxy registration from `ese774_frame` to `grpc_frame`.
- Enabled `DeviceProxy` to create `SyncPixetGrpcClient` and `AsyncPixetGrpcClient`.
- Updated `server_grpc/make_pyi.py` to generate `__init__.pyi` using
  `grpc_frame.make_pyi_device_proxy`.
- Switched from maintaining `__init__.pyi` by hand to generating it with
  `make_pyi.py`.

## 2026.03.25, v0.0.0, nakada

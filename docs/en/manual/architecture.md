# mini_pix architecture and implementation boundaries

<a href="https://ohara-lab-su.github.io/mini_pix/en/manual/architecture.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/manual/architecture.html">日本語</a>

## Implemented control path

```text
Python application → MiniPixCtrl → pypixet / PIXet core → MiniPIX D08-W0313
```

The `pixet_ctrl.py` is a local PIXet SDK wrapper and does not itself perform gRPC communication. The D08-W0313 detector uses Timepix and a 500 µm silicon sensor; its device-specific calibration is documented by the manufacturer. `connect()` selects the first detected device and does not automatically select D08-W0313 by serial number.

## Remote control

```text
Application → DeviceProxy → gRPC client → gRPC server → MiniPixCtrl → PIXet
```

`MiniPixCtrl` controls PIXet on the detector computer. A client from
`mini_pix.server_grpc` calls that controller from a remote computer.

## Data and control

`acquire_frames()` delegates frame acquisition to PIXet, while `acquire_integral()` uses PIXet integral acquisition. Results contain Python dictionaries and NumPy arrays. Local HDF5/TIFF saving is supported; network transport and remote access arbitration are outside this class's responsibility.

The server uses the same units as the local API. See the [server](grpc_server.md)
and [client](device_proxy.md) guides for result handling.

For `acquire_frames()` and `acquire_integral()`, the client saves results
locally by default (`save_local=True`) and returns `result["rc"]`. Use
`return_data=True` for the result dictionary and `save_local=False` to skip
client-side file output.

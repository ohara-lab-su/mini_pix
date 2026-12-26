# gRPC server and local detector control

<a href="https://ohara-lab-su.github.io/mini_pix/en/manual/grpc_server.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/manual/grpc_server.html">日本語</a>

## Server startup

`pixet_grpc_server(grpc_host=..., grpc_port=...)` constructs `MiniPixCtrl`
and connects to the detector by default (`auto_connect=True`). It passes the
controller and `_MiniPixStream` to `create_grpc_server()` and listens on the
configured address without TLS. The startup channel check only tests connectivity.

```text
Remote client → gRPC server → MiniPixCtrl → pypixet / PIXet → MiniPIX D08-W0313
```

## Public operations

| Purpose | Verified `MiniPixCtrl` methods | gRPC exposure |
|---|---|---|
| Connection | `connect()` / `disconnect()` | Available |
| Configuration | `set_mode_all()` / `set_threshold()` / `set_clock()` / `set_bias()` | Available |
| Acquisition | `acquire()` / `acquire_frames()` / `acquire_integral()` | Available |
| Abort and state | `stop()` / `is_running()` / `is_aborting()` / `state()` | Available |
| Frames | `get_frame()` / `get_frames()` / `get_acq_frames()` | Available |

`_MiniPixStream` runs frame and integral acquisitions in a worker and queues
frames from the callback. Check NumPy shape, dtype, byte order and message
size limits when receiving images. Account for concurrent access and detector
connection state when a client loses its connection.

For `acquire_frames()` and `acquire_integral()`, the client saves results
locally by default (`save_local=True`) and returns `result["rc"]`. Use
`return_data=True` for the result dictionary and `save_local=False` to skip
client-side file output.

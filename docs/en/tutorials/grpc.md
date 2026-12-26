# Python API over gRPC

<a href="https://ohara-lab-su.github.io/mini_pix/ja/tutorials/grpc.html">日本語</a>

`grpc_frame` transparently exposes local control methods; it does not introduce detector-specific operations. The authoritative detector API is `MiniPixCtrl`.

| Operation | Local Python API |
|---|---|
| Connection | `connect()` / `disconnect()` |
| Configuration | `set_mode_all()` / `set_threshold()` / `set_clock()` / `set_bias()` |
| Frame acquisition | `acquire_frames(count, sec, ...)` |
| Integral acquisition | `acquire_integral(count, sec, ...)` |
| Common acquisition | `acquire(count, sec, acquisition_type="frames", ...)` |
| Data access | `get_frame()` / `get_frames()` / `get_acq_frames()` |
| State and stop | `state()` / `stop()` / `is_running()` |

Both acquisition wrappers delegate to `acquire()`. The returned dictionary includes `frames`, `frame_count`, and `saved_file`. Use `set_mode_all("Energy")` to select the ToT mode.

Importing `mini_pix.server_grpc` registers `mini_pix` with `register_device_proxy()`.
Aliases are `pixet`, `MiniPix`, `MiniPixCtrl` and `pixet_grpc`. The default
client is `SyncPixetGrpcClient`. Set `async_mode=True` for
`AsyncPixetGrpcClient` and await its asynchronous methods.

For `acquire_frames()` and `acquire_integral()`, the client saves results
locally by default (`save_local=True`) and returns `result["rc"]`. Use
`return_data=True` for the result dictionary and `save_local=False` to skip
client-side file output.

# DeviceProxy integration

<a href="https://ohara-lab-su.github.io/mini_pix/en/manual/device_proxy.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/manual/device_proxy.html">日本語</a>

## Client registration

`MiniPixCtrl` controls PIXet on the detector computer. A client from
`mini_pix.server_grpc` calls that controller from a remote computer.

Importing `mini_pix.server_grpc` registers `mini_pix` with `register_device_proxy()`.
Aliases are `pixet`, `MiniPix`, `MiniPixCtrl` and `pixet_grpc`. The default
client is `SyncPixetGrpcClient`. Set `async_mode=True` for
`AsyncPixetGrpcClient` and await its asynchronous methods.

Read the server state using the `mini_pix.yaml` settings from `example/measure_simple.py`.

```python
from mini_pix.config import Config
from mini_pix.server_grpc import DeviceProxy

config = Config("mini_pix.yaml")
client = DeviceProxy(
    "mini_pix",
    server_ip=config.SERVER_IP,
    server_port=config.SERVER_PORT,
    set_timeout_sec=config.TIMEOUT,
    async_mode=False,
)
print(client.state())
```

## Operations and results

The server manages the detector connection. Clients read `state()` and can
interrupt acquisition with `stop()`. The controller on the server processes
`set_mode_all()` and `set_threshold()`.

For `acquire_frames()` and `acquire_integral()`, the client saves results
locally by default (`save_local=True`) and returns `result["rc"]`. Use
`return_data=True` for the result dictionary and `save_local=False` to skip
client-side file output.

# gRPC integration: design and implementation status

<a href="https://ohara-lab-su.github.io/mini_pix/en/tutorials/grpc_intro.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/tutorials/grpc_intro.html">日本語</a>

## Connection path

`MiniPixCtrl` controls PIXet on the detector computer. A client from
`mini_pix.server_grpc` calls that controller from a remote computer.

```text
Application → DeviceProxy → gRPC client → gRPC server
            → MiniPixCtrl → pypixet / PIXet → MiniPIX D08-W0313
```

## Verified local usage

```python
import logging
from mini_pix.pixet_ctrl import MiniPixCtrl

logger = logging.getLogger("mini_pix")
ctrl = MiniPixCtrl(logger=logger)
if not ctrl.connect():
    raise RuntimeError("Detector connection failed")
try:
    if not ctrl.set_mode_all("Energy"):
        raise RuntimeError("Mode configuration failed")
    result = ctrl.acquire_frames(count=1, sec=1.0)
finally:
    ctrl.disconnect()
```

This is a **local API example**, not a runnable gRPC client example. Set threshold and bias according to the experiment and detector calibration.

## Read status remotely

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

For `acquire_frames()` and `acquire_integral()`, the client saves results
locally by default (`save_local=True`) and returns `result["rc"]`. Use
`return_data=True` for the result dictionary and `save_local=False` to skip
client-side file output.

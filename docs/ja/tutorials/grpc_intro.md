# gRPC連携の設計と実装状況

<a href="https://ohara-lab-su.github.io/mini_pix/en/tutorials/grpc_intro.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/tutorials/grpc_intro.html">日本語</a>

## 通信経路

`MiniPixCtrl` は検出器を接続したPC上でPIXetを操作します。
別のPCから利用する場合は、`mini_pix.server_grpc` のクライアントを通して同じ制御クラスを呼び出します。

```text
Application → DeviceProxy → gRPC client → gRPC server
            → MiniPixCtrl → pypixet / PIXet → MiniPIX D08-W0313
```

## ローカルで確認できる使用法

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

上記は**ローカルAPIの使用例**であり、gRPCクライアントの実行例ではない。しきい値・バイアスは実験条件と校正に応じて設定する。

## リモートから状態を取得する

`example/measure_simple.py` と同じ `mini_pix.yaml` を使って、サーバーの状態を読みます。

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

`acquire_frames()` と `acquire_integral()` は、クライアント側で既定の `save_local=True` なら結果を保存します。
戻り値は既定では `result["rc"]` です。結果の辞書を受け取るには `return_data=True`、
クライアントで保存しない場合は `save_local=False` を指定します。

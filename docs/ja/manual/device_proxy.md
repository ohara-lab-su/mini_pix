# DeviceProxyとの統合

<a href="https://ohara-lab-su.github.io/mini_pix/en/manual/device_proxy.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/manual/device_proxy.html">日本語</a>

## クライアントの登録

`MiniPixCtrl` は検出器を接続したPC上でPIXetを操作します。
別のPCから利用する場合は、`mini_pix.server_grpc` のクライアントを通して同じ制御クラスを呼び出します。

`mini_pix.server_grpc` を読み込むと、`register_device_proxy()` が `mini_pix` を登録します。
別名は `pixet`、`MiniPix`、`MiniPixCtrl`、`pixet_grpc` です。
既定の同期クライアントは `SyncPixetGrpcClient` です。`async_mode=True` で
`AsyncPixetGrpcClient` を選択し、非同期メソッドの結果を `await` で受け取ります。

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

## 操作と戻り値

接続管理はサーバー側で行います。クライアントでは `state()` で状態を読み、`stop()` で測定を中断します。
`set_mode_all()` と `set_threshold()` はサーバー上の制御クラスに処理を委ねます。

`acquire_frames()` と `acquire_integral()` は、クライアント側で既定の `save_local=True` なら結果を保存します。
戻り値は既定では `result["rc"]` です。結果の辞書を受け取るには `return_data=True`、
クライアントで保存しない場合は `save_local=False` を指定します。

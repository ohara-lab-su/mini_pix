# gRPC経由のPython API

<a href="https://ohara-lab-su.github.io/mini_pix/en/tutorials/grpc.html">English</a>

`grpc_frame` はローカル制御APIを透過的に呼び出す通信基盤であり、検出器固有の操作は追加しません。利用可能な検出器制御は `MiniPixCtrl` の公開メソッドを基準とします。

| 用途 | ローカルPython API |
|---|---|
| 接続 | `connect()` / `disconnect()` |
| 設定 | `set_mode_all()` / `set_threshold()` / `set_clock()` / `set_bias()` |
| フレーム測定 | `acquire_frames(count, sec, ...)` |
| 積算測定 | `acquire_integral(count, sec, ...)` |
| 共通測定 | `acquire(count, sec, acquisition_type="frames", ...)` |
| データ参照 | `get_frame()` / `get_frames()` / `get_acq_frames()` |
| 状態・停止 | `state()` / `stop()` / `is_running()` |

`acquire_frames()` と `acquire_integral()` は共通の `acquire()` を呼び出します。測定結果の辞書には `frames`、`frame_count`、`saved_file` などが含まれます。`set_mode_all()` でToT測定を指定する値は `"Energy"` です。

`mini_pix.server_grpc` を読み込むと、`register_device_proxy()` が `mini_pix` を登録します。
別名は `pixet`、`MiniPix`、`MiniPixCtrl`、`pixet_grpc` です。
既定の同期クライアントは `SyncPixetGrpcClient` です。`async_mode=True` で
`AsyncPixetGrpcClient` を選択し、非同期メソッドの結果を `await` で受け取ります。

`acquire_frames()` と `acquire_integral()` は、クライアント側で既定の `save_local=True` なら結果を保存します。
戻り値は既定では `result["rc"]` です。結果の辞書を受け取るには `return_data=True`、
クライアントで保存しない場合は `save_local=False` を指定します。

# gRPCサーバーとローカル制御の関係

<a href="https://ohara-lab-su.github.io/mini_pix/en/manual/grpc_server.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/manual/grpc_server.html">日本語</a>

## サーバーの起動と接続

`pixet_grpc_server(grpc_host=..., grpc_port=...)` は `MiniPixCtrl` を生成し、既定の
`auto_connect=True` で検出器に接続します。`create_grpc_server()` に制御クラスと
`_MiniPixStream` を渡し、指定したアドレスで待ち受けます。接続は暗号化されません。
サーバーの起動時に行うチャネルの疎通確認だけでは測定の成否は判定できません。

```text
Remote client → gRPC server → MiniPixCtrl → pypixet / PIXet → MiniPIX D08-W0313
```

## 公開メソッド

| 用途 | `MiniPixCtrl` の確認済みメソッド | gRPC公開状況 |
|---|---|---|
| 接続 | `connect()` / `disconnect()` | 公開 |
| 設定 | `set_mode_all()` / `set_threshold()` / `set_clock()` / `set_bias()` | 公開 |
| 測定 | `acquire()` / `acquire_frames()` / `acquire_integral()` | 公開 |
| 中断・状態 | `stop()` / `is_running()` / `is_aborting()` / `state()` | 公開 |
| 画像 | `get_frame()` / `get_frames()` / `get_acq_frames()` | 公開 |

`_MiniPixStream` はフレーム測定と積算測定をワーカーで実行し、コールバックからキューを通してフレームを渡します。
画像を受け取る側ではNumPy配列の形状とデータ型、バイト順、メッセージサイズの上限を確認してください。
同時利用時の排他や通信断時の扱いは、検出器の接続状態と併せて確認が必要です。

`acquire_frames()` と `acquire_integral()` は、クライアント側で既定の `save_local=True` なら結果を保存します。
戻り値は既定では `result["rc"]` です。結果の辞書を受け取るには `return_data=True`、
クライアントで保存しない場合は `save_local=False` を指定します。

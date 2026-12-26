# mini_pixの構成と実装境界

<a href="https://ohara-lab-su.github.io/mini_pix/en/manual/architecture.html">English</a> | <a href="https://ohara-lab-su.github.io/mini_pix/ja/manual/architecture.html">日本語</a>

## 実装済みの制御経路

```text
Python application → MiniPixCtrl → pypixet / PIXet core → MiniPIX D08-W0313
```

`pixet_ctrl.py` はPIXet SDKを直接呼び出すローカル制御層であり、gRPC通信を内部で実行しない。実機D08-W0313はTimepix・Si 500 µmセンサーで、個体校正値はメーカーの校正記録に従う。`connect()` は検出された先頭のデバイスを使い、D08-W0313をシリアル番号で自動選択しない。

## リモート制御

```text
Application → DeviceProxy → gRPC client → gRPC server → MiniPixCtrl → PIXet
```

`MiniPixCtrl` は検出器を接続したPC上でPIXetを操作します。
別のPCから利用する場合は、`mini_pix.server_grpc` のクライアントを通して同じ制御クラスを呼び出します。

## データと制御

`acquire_frames()` はPIXetのフレーム測定、`acquire_integral()` はPIXetの積算測定を利用する。測定結果はPythonの辞書とNumPy配列を含む。HDF5/TIFFの保存はローカルクラスで扱うが、ネットワーク転送や遠隔排他制御はこのクラスの責務ではない。

設定の単位はローカルAPIと共通です。[サーバー](grpc_server.md)と[クライアント](device_proxy.md)で保存先と戻り値を確認できます。

`acquire_frames()` と `acquire_integral()` は、クライアント側で既定の `save_local=True` なら結果を保存します。
戻り値は既定では `result["rc"]` です。結果の辞書を受け取るには `return_data=True`、
クライアントで保存しない場合は `save_local=False` を指定します。

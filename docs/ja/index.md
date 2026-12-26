# mini_pix ドキュメント

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/mini_pix/en/index.html)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/mini_pix/ja/index.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fmini_pix-181717?logo=github)](https://github.com/ohara-lab-su/mini_pix/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/mini_pix/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/)

`mini_pix` は ADVACAM の MiniPIX 検出器を PIXet Python API から制御し、
測定した画像を画素ごとの数値として取得する。検出器を接続した PC で直接測定するほか、
別の PC から gRPC 経由で測定し、画像を受け取ることもできる。

`MiniPixCtrl.acquire()` には測定回数 `count` と1回の測定時間 `sec`（秒）を指定する。
時間ごとの変化を調べる場合は `frames` で各画像を取得する。測定全体を1枚の画像で
調べる場合は `integral` で PIXet が積算した結果を取得する。

```{toctree}
 :maxdepth: 2
 :caption: ドキュメント

manual/index
tutorials/index
function/index
api/index
```

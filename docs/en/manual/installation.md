# Installation and runtime requirements

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/mini_pix/en/manual/installation.html)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/mini_pix/ja/manual/installation.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fmini_pix-181717?logo=github)](https://github.com/ohara-lab-su/mini_pix/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/mini_pix/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

`mini-pix` v0.1.7 requires `grpc-frame>=0.5.11` and `device-proxy-factory>=0.0.1`.

At startup, the server
registers its image stream handler through the `stream_obj` argument of
`create_grpc_server()`. The remote viewer receives images through `StreamCall`.
Both features were introduced in 0.5.11. If you pin dependencies, check that
both the server and the client meet both requirements.

Connect the MiniPIX-D08-W0313 over USB without touching the sensor; handle the protective cover carefully. The manufacturer's Quick Start Guide names `Drivers/setup.exe` for Windows, `Drivers/D2xxHelper_v2.0.0.pkg` for macOS, and `Pixet/Windows/setup.exe` for PIXet Pro on Windows. These are **distribution filenames from that edition of the guide**, not a guarantee about current packages.

The supplied Python controller assumes a **Windows PIXet Python SDK** at `C:\opt\ese774\modules\API_PIXet_Pro_1.8.3_Windows_x86_64`. It modifies `PATH`, calls `site.addsitedir()`, and only then imports `pypixet`. Source imports additionally require `numpy`, `h5py`, and `tifffile`. The Python ABI and DLL architecture must match the distributed SDK.

Installing the PIXet Pro GUI and loading the Python SDK are separate checks. First verify detection in the manufacturer's GUI, then check the logged device information from `connect()`. **To use the controller without source changes, the hard-coded SDK path must match the installation.**

Sources: Quick Start Guide p. 2; PIXet Pro User's Manual pp. 4–5; supplied `pixet_ctrl.py` module header.

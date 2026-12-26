# mini_pix documentation

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/mini_pix/en/index.html)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://ohara-lab-su.github.io/mini_pix/ja/index.html)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fmini_pix-181717?logo=github)](https://github.com/ohara-lab-su/mini_pix/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/mini_pix/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)

`mini_pix` controls an ADVACAM MiniPIX detector through the PIXet Python API
and returns the measured pixel values as image arrays. Run measurements on
the detector PC or request them over gRPC and receive the images on another PC.

Pass the number of exposures (`count`) and the duration of each exposure
in seconds (`sec`) to `MiniPixCtrl.acquire()`. Use `frames` to examine changes
between exposures. Use `integral` to retrieve one image integrated by PIXet
over the acquisition.

```{toctree}
 :maxdepth: 2
 :caption: Documentation

manual/index
tutorials/index
function/index
api/index
```

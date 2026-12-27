LightManip Playground 复现（离线包）
====================================

内容
----
- index.html        页面本体（界面、3D 场景、抓取动画都在里面）
- assets/x5/        ARX X5 机械臂模型文件（7 个 GLB，厂家公开模型减面版）
- 启动-Windows.bat  Windows 一键启动
- 启动-Mac-Linux.sh Mac / Linux 一键启动

怎么运行
--------
注意：不要直接双击 index.html。浏览器会拦截本地文件加载机械臂模型，
必须通过一个本地小服务器打开。用下面任一方式：

方式一（推荐）：双击启动脚本
  Windows：双击「启动-Windows.bat」
  Mac/Linux：在终端运行 ./启动-Mac-Linux.sh
  脚本会启动本地服务器并自动打开浏览器（http://localhost:8000）。
  用完关掉脚本窗口即可停止。

方式二：手动
  在本文件夹打开终端，运行：
    python3 -m http.server 8000
  （Windows 上可能是 python -m http.server 8000）
  然后浏览器打开 http://localhost:8000

要求
----
- 现代浏览器（Chrome / Edge / Safari / Firefox 均可），建议开启硬件加速。
- 启动脚本需要电脑装有 Python 3（多数电脑自带；没有的话去 python.org 安装，
  Windows 安装时勾选 Add to PATH）。
- 无需联网：场景、物体、机械臂模型都在包里。
  （页面里的 API key / 分享等联网功能是界面复现，不影响本地游玩；
    Run 抓取为本地模拟动画，不调用真实模型。）

说明
----
- 机械臂为 ARX X5 公开模型（arx5-sdk，MIT 许可），与原站同款。
- 本包为 2026-12-25 的版本：含圣诞雪人帽子、抓取物理感改进。

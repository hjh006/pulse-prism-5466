**#5466 · [从此处核对 V2 的清单、权属、逐镜预览与复验数据](evidence-v2/README.md)**　[直接看时间线](https://github.com/hjh006/pulse-prism-5466/releases/download/v2.0.0/Pulse-Prism-5466-V2-Timeline.jpg)。请以 V2 发行附件为准，旧版文件保留供回溯。

# Pulse-Prism V2 · 最新交付版本（#5466）

**请以 [V2 正式发布及完整下载](https://github.com/hjh006/pulse-prism-5466/releases/tag/v2.0.0) 为准。** 20 个独立资产已逐一与本地核对字节数及 SHA256；完整 336 帧与 397 个包内文件校验通过。

详细提取方法、变更和核验边界见 [V2-DELIVERY.md](V2-DELIVERY.md)。

以下为原 V1 说明，根目录原工程、帧及旧 SHA256SUMS 保留为历史；核验 V1 请使用 [原始固定提交](https://github.com/hjh006/pulse-prism-5466/tree/7679aa036d0305d64b593495163026a5f4045e44)。

---

# 运动手表 · Pulse-Prism

先看 `07_output/Sound.mp4` 或无音轨的 `07_output/Silent.mp4`。两版复用同一条 H.264 视频流，时长 14.000 秒，1280 × 720，24 fps。音效是原创非音乐设计，不表示实物声音。

三段使用独立可编辑场景，按全片时间码顺序拼接。表背光学窗为外观示意，屏幕为自绘图形，不使用健康数据。

| Scene | 全片帧号 | 秒数 | 重渲核对点 | 画面 |
| --- | --- | --- | --- | --- |
| S01 | 1–96 | 4 | 1、48、96 | 机壳边缘、表面玻璃和侧键 |
| S02 | 97–216 | 5 | 97、156、216 | 屏幕、金属与表带微距 |
| S03 | 217–336 | 5 | 217、276、336 | 后盖光学窗外观、表扣运动与整表定场 |

## 编辑、重渲与校验

1. Blender 4.3.2 打开 `01_project/Pulse-Prism.blend`，在场景下拉菜单中选择 S01、S02 或 S03。三个场景各有完整产品、独立相机、材质与扫光动画。每段保留绝对帧号。进入渲染预览，编辑相机曲线或材质中标注 Sweep 的光卡数值曲线。光影采用程序化反射空间模拟，非实物测量。无物理模拟缓存，无外链图片。
2. 在根目录试渲中段一帧，可运行 `blender -b 01_project/Pulse-Prism.blend -S S02 -o //../proof/S02_#### -f 156`。如需整段重渲，在独立副本里分别用 `-S S01 -a`、`-S S02 -a` 和 `-S S03 -a`，将覆盖副本各自目录下的文件。输出为 16 位每通道的 RGB PNG。色彩 AgX，Medium High Contrast。
3. `05_edit/Assembly.blend` 通过相对路径引用三个序列和 WAV。保持路径结构。声音可直接使用，也可在单独目录运行 `python3 sonic.py 5466` 从脚本重新生成，需要 NumPy。编码使用 FFmpeg，在清空输出的副本根目录运行 `sh 05_edit/encode.sh`。请勿覆盖原始文件。
4. `08_preview/S01` 至 `S03` 含每段静音低码率小样、首中尾联系图和同帧对照。完整片另有 `08_preview/Preview.mp4`。Checks.json 记录整片解码、音轨和 336 帧序列比较，Shots.json 记录分段验证，Reopen.json 对照新进程重渲与原帧的 RGB48 像素哈希。同一云端机器的复验不代表另一台设备或另一个 Blender 版本已测试。
5. 从根目录运行 `sha256sum -c SHA256SUMS` 检查包完整性。DELIVERY.md 将文件与委托编号及现有用途对应。没有代签合同、代签权利转让或另授训练许可。

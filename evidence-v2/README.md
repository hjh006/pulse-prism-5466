# 运动手表 · #5466 · 仅核对 V2

[直接看抽帧](https://github.com/hjh006/pulse-prism-5466/releases/download/v2.0.0/Pulse-Prism-5466-V2-Timeline.jpg) · [无声成片](https://github.com/hjh006/pulse-prism-5466/releases/download/v2.0.0/Pulse-Prism-5466-V2-Silent.mp4) · [有声成片](https://github.com/hjh006/pulse-prism-5466/releases/download/v2.0.0/Pulse-Prism-5466-V2-Sound.mp4) · [工程主包](https://github.com/hjh006/pulse-prism-5466/releases/download/v2.0.0/Pulse-Prism-5466-V2-Suite.zip) · [完整发行页](https://github.com/hjh006/pulse-prism-5466/releases/tag/v2.0.0)

**按版本取件**　[发行标签所指提交](https://github.com/hjh006/pulse-prism-5466/commit/a8154b4ca5c0d1bbdb5545bbc33d41c33149f01d) 记录发布节点。[原交付说明](https://github.com/hjh006/pulse-prism-5466/blob/a1a975df28d3bcd81c99516e2e08657333f9143f/V2-DELIVERY.md) 说明取件方式。实际交付以 v2.0.0 的 Release 附件和下列内容摘要锁定。Git 源码归档和仓库根目录保留旧版文件，请勿混入 V2 解压目录。

| 核对对象 | SHA-256 |
|---|---|
| Pulse-Prism-5466-V2-Suite.zip | `7ff761e9bd141f6adcc5cf1801fb02c19f719c50419df0af3332e38a5e7d13e2` |
| 01_project/Pulse-Prism.blend | `278714e312493e6e2a6b63b8f405b6baae70ef726afa9903908b8e891969b723` |
| [manifest.json](manifest.json) | `7b539ed05b96fd5c30bbec5aaa6aa97bde9ad60bfeb604638a9f683751e5fd33` |
| 解压包 [SHA256SUMS](SHA256SUMS) | `7dd16c664642f5b4c9f042afa752501ba36f0059f05bc85d36fc04e559839f92` |

## 画面与八项验收定位

本片含三个可单独编辑的场景。时间段右端为下一镜起点或片尾。各预览目录均有 Preview.mp4、Contact.jpg 和 FrameMatch.jpg。可只取主包复核成片、局部小样和主工程。逐个小样实际解码为 640×360，合计 336 帧、14 秒，见[预览核对](clips.json)。

| 时段 | 帧号 | 画面重点 | 预览目录 |
|---|---|---|---|
| 0–4 秒 | 1–96 | S01 从表壳外缘掠过，依次展现表镜、侧边按钮和壳体之间的接缝。 | `08_preview/S01/` |
| 4–9 秒 | 97–216 | S02 靠近表盘与表带连接处，突出磨砂金属、屏幕图形与腕带细纹的差别。 | `08_preview/S02/` |
| 9–14 秒 | 217–336 | S03 沿背部传感器窗口移向折叠表扣，随后转回整表定场。 | `08_preview/S03/` |

1. 题材和动作按[分镜表](shotlist.csv)与上表逐段看，结构依据及自主设计见[实物参照记录](reference-to-model.md)。
2. 动画相机与模型材质在 `01_project/Pulse-Prism.blend`。Blender 4.3.2，Cycles CPU，每镜采样 17, 17, 17。相机首中尾姿态、网格和材质槽见 [actual.json](actual.json)。本片未采用需要烘焙的物理解算器，[缓存说明](03_cache/README.md)按不适用记录。若要求每镜必须有实际仿真，需要另行核实，不能以关键帧代替。
3. [原制作验收表](acceptance_matrix.csv) 与本次重查分开留存。原验收表采用制作端分项，客户实际答复决定验收。
4. 可编辑性与迁移检查用独立目录和禁用自动执行的全新 Blender 进程。未发现外部库和未打包的文件图像。原生剪辑的相对路径、各段时序与 336 个 PNG 文件名均对应 [assembly.json](assembly.json)。未验证另一台物理机。
5. `01_project` 主场景、`02_assets` 资源、`03_cache` 说明、`04_render` 逐镜 RGB16 PNG、`05_edit` 剪辑和编码、`06_audio` 音效源、`07_output` 双成片、`08_preview` 各镜小样和 `09_evidence` 原始记录均在 V2 完整发行物中。原 manifest 的 files 表含 396 条，含权利文件。
6. [授权与实际文件索引](authorization-index.json) 对应[创作和权属链](RIGHTS.md)、[素材与工具许可记录](BOM.csv)及 [逐件附件](RightsFiles.csv) 的 395 条记录。AI 辅助原创三维制作，沿用本单原创非音乐音效。外观研究资料未作为交付资产引入。仅按实际可授予的商业广告约定使用，未新增独占、转让、再许可、训练用途或品牌背书。未附另行签章的合同，不以清单代签。
7. 实测两版 1280×720、24 fps、336 帧、14.000 秒，视频轨相同。14 秒按每秒 25 元折算人民币 350 元。结算依平台既有约定。
8. 技术复核记录供买方核对，不代表买方验收或平台重新评分。

## 独立核验记录与复跑

2026-12-30，Debian GNU/Linux 13、Blender 4.3.2、FFmpeg 7.1.6。通过公开 Release 取回主包和 14 个分卷。[实测清单](verified-zips.json)记录下载字节和哈希，逐卷在内存读取并核对 ZIP CRC、文件 SHA-256、PNG 文件头和序号。主包 62 个文件含校验清单，336 张 RGB16 PNG 与[逐帧渲染记录](09_evidence/Render.csv)对应，解压内容合计 397/397 条摘要相符，校验清单自身另验。

[原出片时的复渲记录](09_evidence/Rerender.csv) 共 9 条，逐行核对 RGB48LE 摘要相同。复渲记录取自该版工程。本次仅检查记录及重新读取工程、序列和媒体，没有重渲全片。静音版无音轨，有声版为 48 kHz 双声道 AAC。两版实际提取 H.264 视频流均为 `SHA256=09b4fd0c790ec4312cc8b9bed9edb8c776535f61fcd6823094084d4b229f3ced`。

把补件目录保存为 evidence-v2，旁边创建空目录 delivery。下载 Pulse-Prism-5466-V2-Suite.zip 和同前缀全部 14 个 Frames ZIP 到另一空目录。用 [release-sha256.txt](release-sha256.txt) 对下载的 ZIP 做校验（只下载 ZIP 时，在下载目录运行 `grep '[.]zip$' ../evidence-v2/release-sha256.txt | sha256sum -c -`），解压到 delivery。全部媒体、工程和原校验文件都以该目录内的原件为准。进入 delivery 后执行以下命令。

```sh
sha256sum -c SHA256SUMS
blender --factory-startup -noaudio -t 2 -b -Y 01_project/Pulse-Prism.blend --python-exit-code 1 -P ../evidence-v2/inspect_source.py
blender --factory-startup -noaudio -t 2 -b -Y 05_edit/Assembly.blend --python-exit-code 1 -P ../evidence-v2/inspect_assembly.py
for f in 07_output/Silent.mp4 07_output/Sound.mp4; do
  ffprobe -v error -count_frames -show_entries stream=codec_name,codec_type,width,height,r_frame_rate,avg_frame_rate,nb_read_frames,duration,sample_rate,channels -of json "$f"
  ffmpeg -v error -xerror -i "$f" -map 0:v:0 -c copy -f hash -hash sha256 -
done
```

比对 SCENE_JSON 与 ASSEMBLY_JSON、帧数与上列视频流摘要。复核时间随机器而变。本目录中的 manifest.json、SHA256SUMS 和原始记录取自 V2 主包，校验命令只在完整解压的 delivery 中运行。补件自己的文件摘要另列于 [CHECKSUMS.txt](CHECKSUMS.txt)。

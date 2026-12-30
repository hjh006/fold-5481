# Fold V2 · 折叠屏手机商业广告（#5481）

本次修订：[V2 正式 Release](https://github.com/hjh006/fold-5481/releases/tag/v2.0.0)，发布完成后请以 V2 为主。保留 [V1 固定历史版本](https://github.com/hjh006/fold-5481/tree/8d43df7caee06f9bea1448ec2e054a9140516695)。

## 改进
参考公开折叠手机外形比例和常见装配关系，完善机身比例、独立外屏、前置镜头、闪光灯边框、扩散片、扬声器与麦克风孔及倒角。完善双轴铰链、内屏视觉运动、折痕、环绕镜头、反射和展开构图。无品牌原创设计，并非任何型号的复制。

## 下载与使用
- Fold-5481-V2-Sound.mp4 / Fold-5481-V2-Silent.mp4：14 秒、1280×720、24 fps、336 帧。声音为原创非音乐合成音效，静音版无音轨；Timeline.jpg 为分镜预览。
- 将 Fold-5481-V2-Suite.zip 和全部 14 个 Frames 分卷解压到一个空目录，不混入旧版。Suite 内含 Blender 4.3.2 源工程、剪辑工程、音效源、说明、检验记录和权利/来源附件。
- Volumes.csv 记录 15 个 ZIP；SHA256SUMS.txt 对应 398 项文件，根目录 SHA256SUMS 自身不计。使用 sha256sum -c SHA256SUMS 或 macOS shasum -a 256 -c SHA256SUMS。

## 验证和限制
本地核验 398/398 散列、15 个 ZIP、336/336 帧、20 个手工上传资产合计 909792734 字节；两版 ffprobe 实测 14.000 秒、H.264、1280×720、24 fps、336 帧，有声版 AAC 48kHz 双声道。09_evidence/Rerender.csv 记录生产及清理后交付两个版本各镜首中尾独立进程 RGB48LE 一致 18/18，同一机器而非跨机测试。SSIM 均值 0.997297，最低 0.995634（171 帧）。
RIGHTS.md、BOM.csv、RightsFiles.csv、reference-to-model.md 和 acceptance_matrix.csv 均在 Suite 内。公开参考仅作结构研究，未复制品牌标志、网页图片或第三方网格。概念广告不代表真实设备力学、折叠寿命、机械公差、成像或声学性能。买家最终验收为准。

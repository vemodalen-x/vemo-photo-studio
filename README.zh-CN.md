# Lumina Studio｜摄影师的本地选片助手

[下载 Windows x64 预览版](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.1/Lumina.exe) · [观看实机演示](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.1/Lumina-Studio-Demo.mp4) · [English](README.md) · [宣传素材](PRESS.md)

![在本地摄影工作台中查看选片依据和六张候选照片](media/agent.png)

拍完一场活动，打开几千张照片，最费时间的往往是反复翻回去比较。你记得有一张光线很好，但忘了是哪一张。Lumina Studio 让 Agent 先按要求整理候选，最后由你看大图做决定。

## 一句话开始，逐张决定

> 挑选 6 张横幅照片，排除过曝，按时间排序。
>
> 只留 4 张。

![从需求到作品集的完整录制，全部画面使用合成素材](media/workflow.gif)

**9 张素材 → 6 张初选 → 4 张复核 → 3 张作品集。** 这是打包版程序的本地界面录制，使用虚构的建筑系列，另加中英文字幕和点击指示。最后三张来自演示中明确的逐张选择，不是模型自动批准的成片。

| 工作环节 | Agent 做什么 | 摄影师决定什么 |
| --- | --- | --- |
| 整目录审片 | 分批检查清晰度、曝光和疑似闭眼，记录进度 | 确认目录，暂停、续跑、重查失败项 |
| 候选草稿 | 解析需求，在指定范围筛选并排序 | 查看各步骤的数量，补充要求或换片 |
| 逐张复核 | 固定候选顺序，保存独立断点 | 看大图，选入、留作对比或不选，确认后才更新草稿 |
| 作品集 | 整理候选顺序 | 调整编排，保存作品集，按需导出编号样片 |

![逐张复核：画面、进度、决定和备注](media/review.png)

## 第一次使用

1. 下载 EXE 和 [SHA-256 校验文件](https://github.com/vemodalen-x/vemo-photo-studio/releases/download/v0.2.0-beta.1/Lumina-0.2.0-beta.1-sha256.txt)，核对哈希。需要 Windows x64 和 Microsoft Edge WebView2 Runtime。预览版尚未签名，系统可能显示安全提示。
2. 先准备少量照片副本，在摄影工作台选择“导入文件夹”。选定来源后输入需求。可用左上角语言按钮切换中文。
3. 打开“逐张复核入选”，完成后点“更新草稿”。下次打开相同顺序的候选可续看。要保留作品集顺序，请主动保存项目。

```powershell
Get-FileHash -Algorithm SHA256 .\Lumina.exe
```

## 当前边界

- 本地规则解析加技术分析，不需要账号。独立版未内置 Qwen 或通用视觉大模型。GPU 加速为可选项，不承诺所有环节都使用 GPU。
- 单轮交互最多处理 72 张候选，目标为 1 至 48 张。更大的拍摄目录请走整目录任务。自动分析完成不计入逐张目视审核。
- RAW 可能显示相机内嵌预览，不代表原生分辨率对焦检查。导出的样片不等于精修交付；此版不会自动操作 Lightroom、Photoshop 或投稿。
- 本仓库只提供展示和二进制下载，不含项目源码。请使用虚构数据[反馈问题](https://github.com/vemodalen-x/vemo-photo-studio/issues)，勿公开客户照片、真实文件名、地点、日志或图库数据库。

[组件和许可说明](NOTICES.md)

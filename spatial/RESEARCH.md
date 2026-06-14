# 3D 空间照片 — 技术调研与实现说明

## 一、需求
上传一张普通 2D 照片 → 生成可随视角/陀螺仪晃动的「3D 空间照片」。

## 二、核心原理
所有同类产品都是同一套管线：

1. **单目深度估计 (Monocular Depth Estimation)**：从单张 RGB 图预测每个像素的远近，得到深度图。
2. **视差 / 位移渲染 (Parallax / Depth-Image-Based Rendering)**：用深度图驱动几何位移或 UV 偏移，相机随观察角度（鼠标/陀螺仪）轻微移动，近景与远景错位 → 立体空间感（2.5D）。

这就是 Apple Vision Pro 空间照片、Facebook 3D Photo、LeiaPix/Immersity AI、以及华为鸿蒙「3D 影像壁纸」背后的同一思路。

## 三、市面已有能力
| 方案 | 形态 | 说明 |
|---|---|---|
| Immersity AI（原 LeiaPix） | 云端 API/网站 | 2D→3D 动图/空间照片，商用 API |
| Depthify.ai | 桌面/云 | 输出 Apple Vision Pro / Meta Quest 的 MV-HEVC 空间照片/视频；内置 Depth Anything、DPT-MiDaS |
| Apple Depth Pro / SHARP | 研究模型 | 零样本度量深度；单图秒级回归 3D Gaussian |
| **Depth Anything V2** | 开源模型 (NeurIPS 2024) | 目前最强单目深度基模，有 ONNX 权重，可经 Transformers.js 在**浏览器本地**运行（small 仅 25M） |

## 四、华为鸿蒙怎么做的，能不能用
- 华为在 **HarmonyOS 6.1 SP9** 给 Mate 80/70、Pura 80/70 等机型推送了「**3D 影像壁纸**」：对照片做深度估计后，在锁屏做实时视差，**晃动手机（陀螺仪）或双指滑动**呈现立体过渡。入口：设置 > 桌面和个性化 > 壁纸 > 3D 影像。
- **原理与本项目完全一致**（深度估计 + 视差）。
- **但它是系统级闭源能力，未开放第三方 API**，无法直接「接入」。本项目用开源 Depth Anything V2 在网页端复刻同样效果。

## 五、本项目选型（纯前端，契合 Vercel 静态托管）
- **深度估计**：Depth Anything V2 small（`onnx-community/depth-anything-v2-small`，失败回退 V1 `Xenova/depth-anything-small-hf`），经 `@huggingface/transformers` 在浏览器运行，优先 **WebGPU**、回退 **WASM**。
- **渲染**：Three.js 细分网格 + 自定义着色器，顶点按深度沿 Z 位移；相机随鼠标/陀螺仪做视差，并支持自动晃动。
- **导出**：下载深度图 PNG；MediaRecorder 录制一段晃动动画导出为 WebM。
- **隐私**：图片与推理全部在浏览器本地完成，不上传服务器。

## 六、已知取舍
- 位移网格在深度突变边缘会有轻微拉伸（所有 2.5D 方案的通病），非真正多视角重建。
- 首次需从 HF Hub 下载模型（数十 MB），之后浏览器缓存。
- 真正的多视角/补洞（inpainting）方案更重，不适合纯前端，未采用。

## 参考来源
- Depth Anything V2: https://github.com/DepthAnything/Depth-Anything-V2 ， https://depth-anything-v2.github.io/
- Transformers.js（浏览器端深度估计）: https://huggingface.co/docs/transformers.js/index
- Depthify.ai: https://www.depthify.ai/
- Apple Depth Pro: https://machinelearning.apple.com/research/depth-pro
- 华为鸿蒙 3D 影像壁纸: https://www.ithome.com/0/955/608.htm ， https://www.ithome.com/0/952/087.htm

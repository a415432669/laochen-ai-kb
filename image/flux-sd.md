---
title: "FLUX 与 Stable Diffusion：开源出图新王是谁"
date: 2026-07-30
tag: "开源出图"
source: "https://www.cpengx.cn/image/flux-sd.html"
canonical: "https://www.cpengx.cn/image/flux-sd.html"
---

# FLUX 与 Stable Diffusion：开源出图新王是谁

> FLUX 是 2024–2026 年崛起的开源图像模型家族，后来居上，在「文字渲染、手部、细节」上把老 SD 按着打。本篇把 FLUX 和 Stable Diffusion 摆一起，聊聊谁更强、怎么选。

*发布：2026-07-30　|　原文：<https://www.cpengx.cn/image/flux-sd.html>*

FLUX 是 2024–2026 年崛起的开源图像模型家族，后来居上，在"文字渲染、手部、细节"上把老 SD 按着打。本篇把 FLUX 和 Stable Diffusion 摆一起，聊聊谁更强、怎么选。

![新王与旧王](assets/flux-sd-diagram.svg)

*新王与旧王*

## FLUX 强在哪

最被夸的是"能写出不乱码的文字"——老 SD 在图里写字基本翻车，FLUX 能稳住；手、复杂姿态、材质细节也明显更自然。Dev 版质量高，Schnell 版快但略糙。

## 老 SD 还值不值得用

值。它的生态太厚：ControlNet、上万 LoRA、各种采样器和教程，想做精细控制还是它最顺。很多工作流是"FLUX 出底图 + SD 系插件精修"。

## 硬件提醒

FLUX Dev 模型大，12GB 显存勉强跑量化版，要爽跑 24GB 起步。老 SD1.5 在 8GB 都能跑，老显卡友好。

## FLUX 和 SD 差在哪

架构上 FLUX 用的是 rectified flow（流匹配）路线，和 Stable Diffusion 的潜空间扩散不是一套思路，直观感受是"文字理解更准、手部_structure 更稳、小字也能写"。它原生走高分辨率，出图细节密度比早期 SD1.5 强一大截，直逼 Midjourney 的观感。

代价是硬件。FLUX 的 fp8 版也要十几 G 显存，dev 全精度版更吃卡，本地玩家门槛比 SD 高。SD 胜在生态老、模型多、低显存也能跑，老显卡用户暂时还离不开它。简单说：要质量上新选 FLUX，要折腾自由度选 SD。

## 到底怎么选

看三件事：显存、商用授权、要什么效果。显存紧（8–12G）且只想玩玩，SD1.5/SDXL 的量化版最友好；有 16G 以上又想出片质量拉满，FLUX 值得上。商用要盯授权——FLUX 的某些权重对非商用有限制，SD 系开源协议更宽松，做产品别在这上面栽跟头。

工作流上两者能共存：用 FLUX 出主图、用 SD 的 ControlNet/LoRA 生态做精细化，是很多工作室的标配。别陷入"谁取代谁"的争论，按手头显卡和交付要求挑工具，能按时出片的就是好工具。

> **老陈点评**：老陈点评：要"图里有正确文字、手不糊"，上 FLUX；要"无尽插件和老教程"，SD 系仍香。两样都装，按需切。

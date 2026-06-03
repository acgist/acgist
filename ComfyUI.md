# ComfyUI

* https://docs.comfy.org/zh
* https://docs.comfy.org/zh/development/overview
* https://docs.comfy.org/zh/built-in-nodes/overview

## 安装运行

### 安装ComfyUI

```
conda activate comfyui
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt
pip install -r manager_requirements.txt
python main.py --listen=0.0.0.0 --enable-manager
```

### 配置ComfyUI

```
vim user/__manager/config.ini

network_mode = personal_cloud
```

### 扩展功能

```
ComfyUI-GGUF
ComfyUI-KJNodes
ComfyUI-Easy-Use
ComfyUI-Crystools
ComfyUI_essentials
ComfyUI_LayerStyle
ComfyUI-Custom-Scripts

rgthree-comfy
CG Use Everywhere
efficiency-nodes-comfyui

ComfyUI Impact Pack
ComfyUI Impact Subpack

ComfyUI_IPAdapter_plus
comfyui_controlnet_aux
ComfyUI-Advanced-ControlNet

ComfyUI-WanVideoWrapper
ComfyUI-VideoHelperSuite
ComfyUI_UltimateSDUpscale
ComfyUI-Frame-Interpolation
```

## 模型

```
https://modelscope.cn/models/Tongyi-MAI/Z-Image
https://modelscope.cn/models/Tongyi-MAI/Z-Image-Turbo

https://modelscope.cn/models/Wan-AI/Wan2.2-TI2V-5B
https://modelscope.cn/models/Wan-AI/Wan2.2-I2V-A14B
https://modelscope.cn/models/Wan-AI/Wan2.2-T2V-A14B
https://modelscope.cn/models/Wan-AI/Wan2.2-S2V-14B
```

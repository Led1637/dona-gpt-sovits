# 多娜语音模型 · 第 110 轮

中文语音合成权重，从第 80 轮续训至第 110 轮。配套使用 GPT-SoVITS V5 Turbo，SoVITS 文件为 Rank 8 LoRA。

| 权重 | 文件 |
| --- | --- |
| GPT | [vo_130_cn_v5_subtitles_pv80r-e110.ckpt](GPT_weights_v5turbo/vo_130_cn_v5_subtitles_pv80r-e110.ckpt) |
| SoVITS LoRA | [vo_130_cn_v5_subtitles_pv80r_e110_s18480_l8.pth](SoVITS_weights_v5turbo/vo_130_cn_v5_subtitles_pv80r_e110_s18480_l8.pth) |

## 下载权重

使用具有本私有仓库访问权限的 GitHub 账号。安装 [Git LFS](https://git-lfs.com/) 后运行以下命令。两份权重合计约 161 MB。

```powershell
git lfs install
git clone https://github.com/Led1637/mod-tom.git
cd mod-tom
git lfs pull
```

## 在现有 Windows 安装中使用

1. 将这两个权重目录中的文件复制到 GPT-SoVITS 安装根目录下同名的 `GPT_weights_v5turbo` 和 `SoVITS_weights_v5turbo` 目录。
2. 如果已有「角色语音合成」桌面程序，重新打开它，在「模型」里选「从第 80 轮续训 · 第 110 轮」。桌面程序使用本机配置的内置参考音频，合成时直接输入文字即可。
3. 点击「合成语音」，试听后可以点「保存 WAV」。

## 使用 GPT-SoVITS WebUI

1. 按 [GPT-SoVITS 官方中文文档](https://github.com/RVC-Boss/GPT-SoVITS/blob/cuda_graph_accel_v5/docs/cn/README.md) 安装支持 V5 Turbo 的运行环境。将 [V5 Turbo 基础模型和声码器](https://huggingface.co/lj1995/GPT-SoVITS/tree/main/gsv-v5-pretrained) 中的 `s2Gv5turbo.pth` 和 `vocoder.pth` 放到 `GPT_SoVITS/pretrained_models/gsv-v5-pretrained/`。同时按官方安装说明准备中文推理所需的预训练资源。
2. 按上一节的目录放好权重，启动 WebUI，进入「GPT-SoVITS 推理」。分别选中上表的 GPT 和 SoVITS 文件。若下拉框没有显示，刷新模型列表或重启 WebUI。
3. 上传一段同角色、无背景音乐的清晰参考 WAV，输入与音频一致的参考台词，参考语种和目标语种均选中文。可用「肚子好饿，要去吃饭吗？带上我吧。」试合成。参考 WAV 使用你本机已有的音频。

### 建议起点

| 参数 | 建议 |
| --- | --- |
| 切分 | 「凑四句一切」适合长段，单句可选「不切」 |
| 语速、句间停顿 | 1.0、0.2 秒 |
| top_k、top_p、temperature | 10、0.95、0.89 |
| 采样步数 | 先用 V5 Turbo 的 4 步，按听感试 8、16 或 32 步 |
| CUDA Graph | 先关闭 |

## 文件校验

```text
6939d3b876d0af4109c01bbc09f09323ca3f39f92c299b2adbfbd3c96cde3c5f  vo_130_cn_v5_subtitles_pv80r-e110.ckpt
8ab711f978b9829705187282f635d1701ec607f392cf353005bbbc0d22814575  vo_130_cn_v5_subtitles_pv80r_e110_s18480_l8.pth
```

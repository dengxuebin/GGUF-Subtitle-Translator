# GGUF Subtitle Translator

一个独立的 Windows CMD 字幕翻译与样式处理工具，使用 llama.cpp 本地服务调用 GGUF 模型。

**当前版本：V1.0.8** · **输入格式：SRT / ASS** · **目标语言默认：简体中文**

## 功能

- **翻译模式**：逐条翻译字幕，每条成功后立即写入检查点，支持中断续接。
- **双语与纯中文输出**：支持纯中文、双语 SRT，以及带字体/颜色/字号的纯中文 ASS、双语 ASS。
- **ASS 输入**：解析 ASS Dialogue 事件，尽量保留原始时间轴、脚本信息、说话人、边距和特效。
- **独立样式模式**：`--no-trans` 不加载 GGUF、不启动 llama.cpp、不调用翻译 API，只修改字幕样式。
- **四种样式预设**：`movie`、`simple`、`science`、`warm`。
- **语言分色与字体设置**：中文和原文可分别设置颜色、字体和字号。
- **模型适配**：支持 PLaMo PFML3 Direct、Index Direct 和通用 Chat Direct。
- **断点恢复**：逐条保存翻译结果，再次运行同一文件可续接；只改变 ASS 样式时可重建输出而不重新翻译。

## 环境要求

- Windows 10 / 11
- Python 3.10+
- 翻译模式需要支持 server API 的 llama.cpp Windows 构建和文本生成 GGUF 模型
- 仅样式模式（`--no-trans`）不需要 GGUF 或 llama.cpp

仅使用 Python 标准库，无需额外安装 pip 包。

## 快速开始

解压完整 ZIP 文件夹，按需编辑 `config.json` 中的 `llama_exe` 和 `model_path`，然后运行 BAT。

### 翻译 SRT / ASS

```cmd
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.srt" --BS science
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.ass" --BS science
```

SRT 输入会生成：
- `movie.zh.srt`：纯中文 SRT
- `movie.bilingual.srt`：中文在上、原文在下
- `movie.zh.ass`：可设置样式的纯中文 ASS
- `movie.bilingual.ass`：中文和原文分别设置样式的双语 ASS

ASS 输入会生成：
- `movie.zh.ass`：纯中文 ASS
- `movie.bilingual.ass`：双语 ASS

### 不翻译，只调整颜色 / 字体 / 字号

```cmd
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.srt" --no-trans --BS science
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.ass" --no-trans --BS science
```

此模式不会读取或验证模型路径，不启动 llama.cpp，也不会请求翻译 API。SRT 会转换成 ASS，因为 SRT 格式本身不支持字体和颜色；ASS 输入则保留原有时间轴与布局信息并调整样式。

### 自定义中英样式

```cmd
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.srt" --BS science --zh-color "#55D7E8" --en-color "#FFFFFF" --zh-font "Microsoft YaHei" --en-font "Arial" --zh-size 46 --en-size 38
```

常用参数：
- `--BS movie|simple|science|warm`：选择样式预设。
- `--no-trans`：仅修改样式，不翻译。
- `--zh-color` / `--en-color`：中文 / 原文颜色。
- `--zh-font` / `--en-font`：中文 / 原文字体。
- `--zh-size` / `--en-size`：中文 / 原文字号。
- `--color` / `--font` / `--font-size`：同时覆盖两种语言样式。

注意：不翻译模式不会生成另一种语言。只有输入字幕原本含有中文和原文两种语言时，才会按行呈现两种颜色；纯英文字幕输出为单一英文样式。

## 模型与翻译协议

`api_mode: auto` 默认按模型名称识别：
- PLaMo：PFML3 原生 Direct 协议。
- Index-Translate：Index Direct，使用模型推荐的简洁翻译提示。
- 其他 GGUF：通用 Chat Direct。

默认逐条请求，不要求模型返回 JSON 或字幕编号。编号与时间轴由程序维护。常见错误（请求失败、空译文）才会进行技术重试，不对正常译文执行 AI 二次润色。

## 检查点与测试

- 检查点位于输入字幕旁边的 `.gguf_translate.checkpoint.json` 文件。
- 每条字幕翻译成功后立即写盘；中断后再次运行同一输入即可续接。
- 修改输出样式不会使翻译检查点失效。
- 运行内置测试：

```cmd
py -3 translate_srt.py --self-test
for %F in (tests\\test_*.py) do py -3 "%F"
```

V1.0.8 包含 9 个独立测试脚本，覆盖 SRT/ASS 解析与输出、语言分色、样式覆盖、检查点重建，以及模拟 API 的 Generic / Index / PLaMo 回归。模拟 API 测试不等同于真实 GGUF 推理或 Windows / Intel Arc 实机渲染。

## 版本与下载

查看 [Releases](https://github.com/dengxuebin/GGUF-Subtitle-Translator/releases) 获取正式发行包。V1.0.8 ZIP 的 SHA256：

```text
3dca71c6753623287dcf5ff5417ba766b2d110043dfb7b17b575a2ef22029472
```

## 限制

- 暂不支持 SSA / VTT。
- ASS 的 `[Events]` 中 `Text` 字段须按标准格式位于最后。
- 复杂卡拉 OK 逐字动画的原文控制标签会保留，但译文不会自动获得完全对应的逐字动画效果。
- 真实推理速度与兼容性取决于模型、量化、llama.cpp 构建和硬件。

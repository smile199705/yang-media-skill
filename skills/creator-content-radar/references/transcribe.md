# 本地转写 · whisper.cpp 自动安装与调用

默认链路：**本地 `whisper-cli`（whisper.cpp）**。无 CLI 或无中文模型时按下列步骤自动安装；仍失败再降级到 `transcribe` skill（OpenAI API）。

## 0. 探测（每次转写前）

```bash
command -v whisper-cli || command -v whisper-cpp
command -v ffmpeg
```

模型常见位置（按序找第一个存在的 `ggml-*.bin`，优先 `small` / `medium`）：

```text
$WHISPER_MODEL_PATH          # 用户显式指定
~/.cache/whisper/ggml-small.bin
~/models/whisper/ggml-small.bin
/opt/homebrew/share/whisper-cpp/ggml-small.bin
```

有 CLI + 模型 → 直接转写。缺任一 → 走安装。

## 1. 自动安装 CLI（macOS / Homebrew）

```bash
brew install whisper-cpp ffmpeg
# 安装后二进制一般为：/opt/homebrew/bin/whisper-cli
```

无 Homebrew：告知用户先装 [brew](https://brew.sh)，或改用下方 API 降级，**不要**用破解/盗版安装包。

Linux 可改为从 [ggerganov/whisper.cpp](https://github.com/ggerganov/whisper.cpp) 编译；本 Skill 默认按 macOS brew 路径写。

## 2. 自动下载中文模型

推荐默认 **`ggml-small.bin`**（中文够用、速度可接受）。需要更高精度再换 `medium`。

优先国内镜像，失败再官方：

```bash
MODEL_DIR="${WHISPER_MODEL_DIR:-$HOME/.cache/whisper}"
mkdir -p "$MODEL_DIR"
cd "$MODEL_DIR"

# 1) hf-mirror（国内）
curl -L --fail -C - -o ggml-small.bin \
  "https://hf-mirror.com/ggerganov/whisper.cpp/resolve/main/ggml-small.bin" \
|| \
# 2) Hugging Face 官方
curl -L --fail -C - -o ggml-small.bin \
  "https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.bin"
```

下载后校验文件非空（至少数十 MB）。失败则停止本地链路，改 API。

## 3. 标准转写命令

```bash
# 抽音频
ffmpeg -y -i "原片.mp4" -vn -ac 1 -ar 16000 "音频.wav"

# 转写（中文）
whisper-cli \
  -m "$HOME/.cache/whisper/ggml-small.bin" \
  -l zh \
  -f "音频.wav" \
  -otxt \
  -of "逐字稿"

# 产出：逐字稿.txt（whisper-cli 会写 逐字稿.txt）
```

说明：
- `-l zh`：中文内容必加。
- 若只有 mp3：可直接给 `whisper-cli`（其支持 mp3），或先转 wav。
- 深拆时再人工校对为 `逐字稿-校对版.md`，专名对帧纠错。

## 4. 降级：API（`transcribe` skill）

本地安装或下载失败、或用户明确要快时：

1. 确认 `OPENAI_API_KEY` 已设置（勿让用户把 key 贴进聊天）。
2. 调用 `~/.codex/skills/transcribe` 的 CLI，或同等 OpenAI 转写接口。
3. 结果仍写入帖子目录的 `逐字稿.txt`。

## 5. Agent 执行清单

- [ ] 探测 `whisper-cli` / `ffmpeg`
- [ ] 探测或下载 `ggml-small.bin` 到 `~/.cache/whisper/`
- [ ] 抽音频 → 转写 → 写入帖子目录
- [ ] 失败则说明原因并走 API，不静默空文件
- [ ] 不把模型/bin 路径写死进业务文档；用环境变量或探测结果

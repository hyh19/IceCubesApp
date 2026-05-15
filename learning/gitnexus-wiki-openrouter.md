# GitNexus Wiki（OpenRouter）

在仓库根目录生成基于知识图谱的 Wiki 文档。通过 OpenRouter 调用任意兼容模型；模型 ID 由环境变量指定，便于随时更换。

## 前置条件

1. 已安装 GitNexus CLI（`gitnexus` 或 `npx gitnexus`）
2. 仓库已索引：`gitnexus analyze`
3. 拥有 [OpenRouter](https://openrouter.ai/) API Key（`sk-or-...`）
4. 在 [OpenRouter Models](https://openrouter.ai/models) 选定模型 ID，并设置环境变量：

```bash
export OPENROUTER_API_KEY="sk-or-..."
export OPENROUTER_MODEL="provider/model-name"   # 按需在 OpenRouter 上更换
```

## 完整命令

```bash
gitnexus wiki \
  --provider openai \
  --model "$OPENROUTER_MODEL" \
  --base-url https://openrouter.ai/api/v1 \
  --api-key "$OPENROUTER_API_KEY"
```

单行版：

```bash
gitnexus wiki --provider openai --model "$OPENROUTER_MODEL" --base-url https://openrouter.ai/api/v1 --api-key "$OPENROUTER_API_KEY"
```

## 参数说明

| 选项 | 值 | 说明 |
|------|-----|------|
| `--provider` | `openai` | OpenRouter 为 OpenAI 兼容 API，使用默认 provider |
| `--model` | `$OPENROUTER_MODEL` | OpenRouter 上的模型 ID，换模型时只改环境变量 |
| `--base-url` | `https://openrouter.ai/api/v1` | OpenRouter API 根地址 |
| `--api-key` | `$OPENROUTER_API_KEY` | 首次使用会保存到 `~/.gitnexus/config.json`，之后可省略 |

## 常用可选参数

| 场景 | 追加参数 |
|------|----------|
| 强制全量重新生成 | `-f` 或 `--force` |
| 显示 LLM 请求与响应 | `-v` 或 `--verbose` |
| 生成后发布为 GitHub Gist | `--gist` |
| 分组后暂停，人工审模块结构 | `--review` |
| 并行 LLM 调用数（默认 3） | `--concurrency 5` |

示例（强制全量 + 详细日志）：

```bash
gitnexus wiki -f -v \
  --provider openai \
  --model "$OPENROUTER_MODEL" \
  --base-url https://openrouter.ai/api/v1 \
  --api-key "$OPENROUTER_API_KEY"
```

## 指定路径

不在仓库根目录执行时，可在末尾传入路径：

```bash
gitnexus wiki /Users/hyh/repos/IceCubesApp \
  --provider openai \
  --model "$OPENROUTER_MODEL" \
  --base-url https://openrouter.ai/api/v1 \
  --api-key "$OPENROUTER_API_KEY"
```

## 参考

`gitnexus help wiki` 中的完整选项列表见 GitNexus CLI 帮助。

# 用 tree 查看 Swift 源码（排除 Tests）

在项目根目录执行：

```bash
tree -P '*.swift' -I 'Tests' --prune --matchdirs
```

## 命令说明

| 选项 | 作用 |
|------|------|
| `-P '*.swift'` | 只显示匹配该通配符的文件（可多次使用 `-P` 指定多个模式） |
| `-I 'Tests'` | 忽略名为 `Tests` 的目录及其全部子内容 |
| `--prune` | 不显示空目录，输出更简洁 |
| `--matchdirs` | 与 `-P` 联用时，本身不匹配模式的父目录，只要其下仍有匹配的 Swift 文件，仍会显示在树中 |

## 在本项目中的效果

- **会显示**：例如 `Packages/Models/Sources/` 下的 `.swift` 源码
- **不会显示**：例如 `Packages/Models/Tests/ModelsTests/` 下的测试文件

IceCubesApp 中测试代码通常位于各 Package 的 `Tests/` 目录下，该命令适合快速浏览「非测试」Swift 文件结构。

## 常用变体

限制目录深度（例如 3 层）：

```bash
tree -L 3 -P '*.swift' -I 'Tests' --prune --matchdirs
```

同时忽略多个目录（用 `|` 连接）：

```bash
tree -P '*.swift' -I 'Tests|.build|DerivedData' --prune --matchdirs
```

## 前置条件

macOS 默认可能未安装 `tree`，可通过 Homebrew 安装：

```bash
brew install tree
```

## 替代方案（find）

若只需要文件列表、不需要树形结构：

```bash
find . -name '*.swift' -not -path '*/Tests/*' -not -path '*/.*'
```

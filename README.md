# Claude Env Precheck

让 Claude Code 在搭建新项目之前**自动审计环境**，列出所需依赖并标注哪些已有、哪些需要安装、预估磁盘占用，避免项目写到一半才发现环境跑不通。

## 为什么需要这个 Skill？

在 Claude Code 中搭建项目时，Claude 通常会**直接开始创建文件**，跳过环境检查。这会导致：

- npm install 失败 → 排查半天发现是路径问题
- 缺少 Python/Node → 项目框架都搭好了，依赖装不上
- 不知道 node_modules 有多大 → 磁盘满了

这个 skill 让 Claude 在动手之前**先回答三个问题**：

1. 需要什么环境？
2. 你有哪些了？
3. 还有什么需要装？

## 安装

将仓库克隆到 Claude Code 的 skills 目录：

### 方式一：复制到全局 skills

```bash
mkdir -p ~/.claude/skills/
cp SKILL.md ~/.claude/skills/env-precheck.md
```

重启 Claude Code 后，在会话中可以使用 `/env-precheck` 调用，或者在搭建新项目时自动触发。

### 方式二：作为项目 skill

```bash
cp SKILL.md /你的项目/.claude/skills/env-precheck.md
```

仅对当前项目生效。

## 效果示例

```
## 🔍 环境审计 — 个人网站项目

### 运行时
| 依赖 | 状态 | 版本 |
|------|------|------|
| Node.js | ✅ 已有 | v24.14.0 |
| npm | ✅ 已有 | 11.9.0 |

### 包依赖 (npm)
| 包名 | 大小 | 用途 |
|------|------|------|
| react + react-dom | ~200 KB | UI 框架 |
| vite + @vitejs/plugin-react | ~8 MB | 构建工具 |
| i18next + react-i18next | ~300 KB | 国际化 |

### 系统依赖
| 工具 | 状态 |
|------|------|
| git | ✅ 已有 |

### 📦 总预估
- node_modules: ~50-80 MB
- 安装时间: ~1-2 分钟

### ⚠️ 环境限制
- WSL UNC 路径 (`\\wsl.localhost\...`) 不支持 npm 脚本
  → 建议: 项目放在 `C:\Users\...` 路径下
```

## 自定义

编辑 `SKILL.md` 中的 `trigger` 字段来调整触发条件，或修改输出模板来适配你的项目类型。

## 许可

MIT License — 详见 [LICENSE](./LICENSE)。

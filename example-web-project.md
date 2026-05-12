# 示例：个人网站项目的环境审计输出

以下是一次真实的环境审计对话记录（用户说："帮我用 React+Vite 做个个人网站"）。

---

## 🔍 环境审计 — 靳国豪个人网站

### 运行时

| 依赖 | 状态 | 版本 | 说明 |
|------|------|------|------|
| Node.js | ✅ 已有 | v24.14.0 | `C:\Users\utawe\AppData\Local\...` |
| npm | ✅ 已有 | 11.9.0 | 随 Node 附带 |
| Python | ✅ 已有 | 3.14 | 用于解析 docx 简历文件，非必须 |

### 包依赖 (npm)

| 包名 | 类别 | 大小 | 用途 |
|------|------|------|------|
| react | 运行时 | ~10 KB | UI 框架 |
| react-dom | 运行时 | ~130 KB | DOM 渲染 |
| i18next | 运行时 | ~50 KB | 国际化核心 |
| react-i18next | 运行时 | ~15 KB | React 绑定 |
| vite | 开发 | ~8 MB | 构建工具 |
| @vitejs/plugin-react | 开发 | ~2 MB | React JSX 支持 |

### 系统依赖

| 工具 | 状态 | 用途 |
|------|------|------|
| git | ✅ 已有 | 版本管理 |

### 📦 总预估

```
node_modules:  ~50-80 MB（70 个包）
dist/:         ~300 KB（gzip 后 ~85 KB）
安装时间:      ~30 秒
项目总大小:    < 100 MB
```

### ⚠️ 环境限制

| 问题 | 影响 | 解决方案 |
|------|------|----------|
| WSL UNC 路径不支持 CMD.EXE | npm install 会失败 | 项目必须放在 `C:\Users\...` 下 |
| esbuild 需要原生二进制 | postinstall 脚本在 UNC 路径下报错 | `npm install --ignore-scripts` 可解决 |

### 🎯 结论

- **可建** — 所有依赖就绪，环境无阻塞问题
- **注意** — 项目必须放在 Windows 本地路径（`C:\Users\utawe\claude_work\jianli\`）
- **预估** — 从头搭建 + 开发完成约 30 分钟

---

## 实际结果

按审计结论操作后：

- `npm install` → 成功，6 秒，70 个包
- `npx vite build` → 成功，1.06 秒，产物 260KB JS + 11KB CSS
- 开发服务器 `localhost:5173` → 正常运行

**环境审计避免了的问题：** 最初项目创建在 WSL UNC 路径下，npm install 持续失败。如果提前做审计（写入 CLAUDE.md），后续会话也能看到这个限制。

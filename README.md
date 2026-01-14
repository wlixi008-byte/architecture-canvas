# 🚀 Obsidian Architecture Canvas (CDD)

[![Obsidian](https://img.shields.io/badge/Obsidian-Canvas-purple)](https://obsidian.md/canvas)
[![Methodology](https://img.shields.io/badge/Methodology-CDD-blue)](https://github.com/shareAI-lab/kode)

这是一个基于 **Obsidian Canvas** 的可视化架构白板，旨在通过 **Canvas-Driven Development (CDD)** 模式驱动 AI Agent (Kode) 进行高效开发。

## 🌟 核心能力

- **单一真相源 (SSOT)**: 画布即设计，代码即实现。所有的架构变更优先在画布上体现。
- **逆向工程**: 自动扫描项目目录，生成对应的 2D 架构地图。
- **正向生成**: 在画布上拖拽节点、建立连线，驱动 AI 自动生成 Python/TS 代码骨架及 `import` 依赖。
- **视觉语义**:
  - 🔴 **红色 (Color 1)**: 入口层 (Entry/API/Gateway)
  - 🟡 **黄色 (Color 3)**: 业务逻辑层 (Core Logic/Services)
  - 🔵 **青色 (Color 5)**: 数据持久化层 (Database/Models)
  - 🟠 **橙色 (Color 2)**: 工具类/辅助模块 (Utils)

## 🛠 使用方法

### 1. 安装环境
- 安装 [Obsidian](https://obsidian.md/) 软件。
- 确保你拥有 [Kode Agent](https://github.com/shareAI-lab/kode) 或类似的 CDD 驱动型 AI。

### 2. 初始化项目
将本仓库的 `architecture.canvas` 放入你的项目根目录，运行同步脚本：
```bash
python skills/canvas-agent/scripts/canvas_sync.py
```

### 3. 可视化设计
在 Obsidian 中打开 `architecture.canvas`：
- **设计模块**: 右键添加卡片，定义模块职责。
- **定义依赖**: 通过连线（Edge）从调用方指向被调用方。
- **调整层级**: Y 轴坐标越高，层级越高；上层节点调用下层节点。

### 4. 驱动 AI 实现
对 AI 说：
> "我已经更新了架构白板，请根据新设计的连线实现业务逻辑。"

## 📌 协作规范
- 任何架构级的变更必须先更新 `.canvas` 文件。
- 保持 `AGENTS.md`、`CHANGELOG.md` 与画布的同步。

---
🤖 *Generated with [Kode Agent](https://github.com/shareAI-lab/kode)*

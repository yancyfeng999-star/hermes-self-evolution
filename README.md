# Hermes Self Evolution

让 Hermes Agent 自动积累知识、跨会话进化的 skill。

## 核心理念

任务完成后问一个问题：**"这次学到的东西值得记住吗？"**

- 值得 -> 分类存储到合适的位置
- 不值得 -> 跳过，零负担

## 存储分类

| 学到的是什么 | 存到哪里 |
|------------|---------|
| 事实 / 偏好 / 环境细节 / 踩坑记录 | `memory` 工具 |
| 可复用的流程（有触发条件） | `skill_manage` |
| 领域知识 / 概念 / 参考 | `llm-wiki` |

## 安装

```bash
mkdir -p ~/.hermes/skills/software-development/self-evolution
cp skills/self-evolution/SKILL.md ~/.hermes/skills/software-development/self-evolution/
```

无需重启，下次对话自动生效。

## 触发条件

只在有意义的工作后触发：
- 修复了非平凡的 bug
- 发现工具的坑或环境细节
- 找到了更好的工作流
- 被用户纠正过行为
- 完成了复杂任务（5+ 工具调用）

简单问答、一次性命令不会触发任何额外操作。

## 设计原则

1. **不创建新工具** — 直接复用 Hermes 已有的 memory、skill_manage、llm-wiki
2. **不是每个任务都触发** — 只在"有东西值得沉淀"时才做
3. **防膨胀** — 内存条目 <100 字符，不保存任务进度和会话日志

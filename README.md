# Save Context — Claude Code 对话上下文持久化技能

将当前对话中的关键决策、阻塞问题、配置状态、重大修改提炼为项目纪要，写入当前项目根目录的 `CLAUDE.md`，使新对话可以无缝接续。

## 安装

将 `SKILL.md` 复制到 Claude Code 的 skills 目录：

- **Windows**: `%USERPROFILE%\.claude\skills\save-context\SKILL.md`
- **macOS/Linux**: `~/.claude/skills/save-context/SKILL.md`

安装后重启 Claude Code，或输入 `/save-context` 验证是否识别该命令。

## 触发方式

| 方式 | 示例 |
|------|------|
| 斜杠命令 | `/save-context` |
| 自然语言 | "细节记录"、"记录上下文"、"保存项目纪要" |

## 功能

1. **智能提取**：自动回顾对话，按 🔴关键决策 / 🟡当前阻塞 / 🔵配置状态 / 🟢重大修改 四类提炼
2. **去重合并**：检测已有纪要，支持更新（自动剔除过时内容）或覆盖
3. **关键词触发**：新对话中仅在用户提到相关关键词时才询问是否继续，避免无关对话中打扰
4. **跨平台**：Windows / macOS / Linux 均可用
5. **安全写入**：使用 HTML 标记界定纪要边界，更新时不会误删 CLAUDE.md 其他内容

## 纪要示例

```markdown
<!-- save-context:start:{"project_id":"gear-fault-analysis","git_remote":"https://github.com/user/gear-fault.git","repo_root":"C:/Users/user/Desktop/故障下"} -->

## 项目纪要：齿轮故障分析

> 最后更新：2026-05-23 18:30
> 触发关键词：齿轮, 故障, 啮合刚度, composite, dancan

### 关键决策
- normal 和 fault 统一使用 energy_stiffness_fault + 零故障参数，确保同一物理模型
- 势能法刚度通过 get_stiffness_scale() ×2.0 缩放到能量法量级

### 当前阻塞
- 单齿故障对综合刚度平均影响仅 0.08%，需找更敏感的表征方法

### 配置状态
- stiffness_config: method='composite'
- 入口: dancan_fault.m / dancan_normal.m

### 重大修改
- build_stiffness_table.m: 'normal' 分支改用 energy_stiffness_fault + 零参数
- phase_portrait.m: 魔法数字相位检测 → 向量化

### 触发规则
仅在用户提到以上任一触发关键词时，才主动询问是否继续此项目。未命中关键词时不得提及此纪要。

<!-- save-context:end -->
```

## 许可证

MIT License — 详见 [LICENSE](LICENSE)

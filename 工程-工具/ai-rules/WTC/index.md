# WTC 主项目规则

**适用范围**: 仅 WorldTourCasino 主项目

本目录包含主项目的所有 AI 规则。这些规则只在主项目根目录工作时应用。

---

## 📚 规则列表

### 核心开发

- [专业术语](/工程-工具/ai-rules/WTC/terminology) - 项目专有概念和术语
- [Shell 脚本](/工程-工具/ai-rules/WTC/shell-scripts) - zsh 规范和最佳实践
- [配置同步](/工程-工具/ai-rules/WTC/config-sync) - settings.json ↔ workspace 同步 📜 **强制**
- [CCB 控件访问](/工程-工具/ai-rules/WTC/ccb-controller-binding) - 不遍历查找控件，用 jsController + 成员变量绑定 📜 **强制**

### Git 工作流

- [Git 提交](/工程-工具/ai-rules/WTC/git-commits) - 提交格式和收口边界 📜 **强制**

### 文档管理

- [文档记录](/工程-工具/ai-rules/WTC/doc-workflow) - 如何使用 docs 子项目记录

---

## 📖 历史参考文档

以下文件作为历史参考保留（不会自动加载）：

- [core-rules.md](/工程-工具/ai-rules/WTC/core-rules) - 旧规则体系的转发页
- [CLAUDE-REFERENCE.md](/工程-工具/ai-rules/WTC/CLAUDE-REFERENCE) - 综合参考文档（仅供查阅）

**当前规则体系**: OpenSpec 定义权威语义，`AGENTS.md` 保留共享常驻内核与条件路由，
`CLAUDE.md` 是指向它的符号链接。详见
[项目规则与基础上下文维护](/工程-工具/ai-rules/shared/rule-maintenance)。

---

**最后更新**: 2025-10-15
**维护者**: WorldTourCasino Team

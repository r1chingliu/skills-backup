# Claude Code Skills Backup

备份所有安装的 Claude Code Skills。

## 当前安装的 Skills

| Skill | 来源 | 说明 |
|-------|------|------|
| **Superpowers** | obra/superpowers | TDD、调试、代码审查等开发工作流 |
| **frontend-design** | anthropics/skills | 高质量前端设计 |
| **docx/pptx/pdf/xlsx** | anthropics/skills | Office 文档处理 |
| **web-access** | eze-is/web-access | 浏览器 CDP 自动化 |
| **claude-mem** | thedotmack/claude-mem | 持久化记忆系统 |
| **skill-creator** | anthropics/skills | 创建和改进其他技能 |

## 恢复 Skills

```bash
# 复制 skills 到 Claude Code 目录
cp -r claude-skills-backup/skills/* ~/.claude/skills/
```

## 更新备份

```bash
cd claude-skills-backup
git add .
git commit -m "更新 skills 备份"
git push
```

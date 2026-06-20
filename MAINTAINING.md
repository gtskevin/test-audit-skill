# 维护者文档 — test-audit

> 本仓库有两类读者:`README.md` / `README.zh-CN.md` 是公开门面(给用户看),本文件是维护者内部文档(给自己看)。公开门面改动遵循 readme-craft 规范;skill 行为改动遵循下面的维护仪式。

这个目录既是 Claude Code 的 live skill(`skill.md` 从这里加载),也是它自己的 git 仓库——版本史就是提交历史。

## 维护仪式(每次改 skill.md 时)

1. **先快照旧版**(基线 + 回滚点):
   ```bash
   cp -r ~/.claude/skills/test-audit /tmp/claude/test-audit-snapshot-vX.Y
   ```
2. 修改 `skill.md`。
3. **过一遍 `test-prompts.json`**:开新会话逐个输入 prompt,对照 `expected` 检查行为。重点跑陷阱场景——id 4(多 repo 假绿灯)、id 5(坏地基)、id 7(跨服务边界)。在真实工作区跑会写入测试文件,建议在 sacrificial 副本上跑,或等下次真实调用时顺带验证。
4. 满意后提交:`git add -A && git commit`,并在 [CHANGELOG.md](CHANGELOG.md) 记一行。

## 飞轮(pitfall 回流)

运行中同一新失败模式出现 ≥2 次 → 往 `skill.md` 的 Common Pitfall Patterns 加一行并 commit。`skill.md` 末尾的 "Feed the Pitfall Table" 收尾仪式会提醒执行 agent 自己做这件事。

## 公开门面维护

- `README.md`(英文)/ `README.zh-CN.md`(中文)需同步修改——改了一边必须过一遍另一边。
- `assets/banner.svg` 的版本号/标语改动频率低;升大版本时记得更新 README badge 里的版本号。
- 面向外部用户的贡献流程见 `CONTRIBUTING.md`;踩坑表回流是其中最高价值的贡献。

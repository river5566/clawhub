# skills-local

本地固定技能目录（稳定模式）。

## 目标
- 常用技能固定在本地，不依赖 ClawHub 实时可用性。
- 更新走你自己的 git 仓库（Gitee/GitHub）。
- ClawHub 仅用于偶尔发现新技能。

## 目录结构
- `registry/`：本地可用技能（每个技能一个子目录，内含 `SKILL.md`）
- `manifest.json`：记录技能清单与来源

## 推荐流程
1. 在 `registry/` 放入常用技能（例如 playwright、skill-vetter）
2. 提交到你的 git 仓库
3. 在新机器执行同步脚本拉取更新

## 同步方式
- 初始化：`bash scripts/skills_local_sync.sh init <git_repo_url>`
- 更新：`bash scripts/skills_local_sync.sh pull`
- 推送：`bash scripts/skills_local_sync.sh push "update skills"`

## 说明
此目录是“稳定源”，不是 OpenClaw 自动安装器本身。
你可将技能内容从此处按需复制到 `skills/` 或直接在此维护。

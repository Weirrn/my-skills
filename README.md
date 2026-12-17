# my-skills

个人 AI Agent Skills 仓库，用于跨电脑同步自定义协作规范与工具技能。

## 包含的 Skills

- `project-init/`：初始化或接管 Git / SVN / 无版本控制项目，统一 Codex、Claude Code、Gemini CLI、DeepSeek 入口，建立知识地图与轻量 Spec 开发规范（内置 `templates/AGENTS.md` 与 `templates/change.md`，可脱离上级工作区独立使用）。

## 新电脑安装

克隆仓库后，将对应 Skill 目录复制或软链接到用户全局 Skills 目录即可。

### Windows (PowerShell)

```powershell
git clone <你的仓库地址> my-skills
# 方式 1：目录联接（推荐，git pull 后自动同步）
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\project-init" "$PWD\my-skills\project-init"

# 方式 2：直接复制
# Copy-Item -Recurse -Force ".\my-skills\project-init" "$env:USERPROFILE\.agents\skills\project-init"
```

### macOS / Linux

```bash
git clone <你的仓库地址> my-skills
mkdir -p ~/.agents/skills
ln -s "$(pwd)/my-skills/project-init" ~/.agents/skills/project-init
```

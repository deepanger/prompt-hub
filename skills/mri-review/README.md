# mri-review 安装

```
mri-review/
├── SKILL.md                 # 编排流程（主 agent 读）
├── perspectives/            # 四个视角的说明
├── references/              # 级别定义、finder / refuter 的规则和输出格式
└── agents/                  # 需要复制到 OpenCode 的 agents 目录
```

## 1. 安装（PowerShell）

```powershell
$oc = "$HOME\.config\opencode"
Copy-Item -Recurse .\mri-review "$oc\skills\mri-review"
Copy-Item .\mri-review\agents\*.md "$oc\agents\"
```

> 旧版 OpenCode 的目录名是单数（`skill/`、`agent/`），按你的版本调整。

## 2. 配置模型

- `agents/mri-refuter.md`：把 `model` 改成 `opencode models google` 输出中的实际 ID。
- `agents/mri-finder.md`：默认继承主 agent 的模型（GPT）。如果你有时会用 Gemini 当主模型，就显式写上 GPT 的 ID，保证 finder 和 refuter 始终属于不同模型家族。

## 3. 使用

```
用 mri-review 审查 PR 123
mri review feature/config-loader all
mri review main..HEAD arch,cog
mri review 123 all -sub
```

不指定视角时，会先给出推荐，等你确认后再开始。

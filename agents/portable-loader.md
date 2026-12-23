# skill-failure-memory · 便携加载指南

## 环境要求

- Python 3.10+
- `pip install pandas pyarrow`

无需外部数据、无需账号、无需网络。

## 加载步骤

1. 进入 skill 根目录 `skill-failure-memory/`
2. 安装依赖：`pip install pandas pyarrow`
3. 跑测试：`python 开发产物/scripts/test.py`
4. 跑实验：`python 开发产物/scripts/build.py`
5. 校验产物：`python 开发产物/scripts/validate_build.py`

## 产物位置

- `生产产物/数据库.parquet` — 对照实验明细
- `生产产物/实验摘要.json` — 对照结论
- `生产产物/sample_dashboard.html` — 看板

## Runtime entrypoints

Keep the whole repository together. Read [SKILL.md](../SKILL.md) first and use [skill.yml](../skill.yml) for the CLI paths. Run commands from the repository root unless a step explicitly changes directories.

- Codex uses the root declaration and [OpenAI metadata](openai.yaml).
- Claude Code can load the root declaration and follow the development instructions in [开发产物/SKILL.md](../开发产物/SKILL.md).
- Cursor can load the [Cursor rule](cursor-rule.mdc) with the root declaration.
- For Hermes and OpenClaw, register the repository directory as a skill and use the root declaration. Keep all relative paths intact.

Use only authorized data. Keep credentials outside the repository and request explicit approval before making external calls.

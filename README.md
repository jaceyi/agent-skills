# Agent Skills

[![skills.sh](https://skills.sh/b/jaceyi/agent-skills)](https://skills.sh/jaceyi/agent-skills)

面向 AI 编程助手的可复用技能。

## 项目接手扫描

[`onboard-existing-project`](skills/onboard-existing-project/SKILL.md) · `2.0.0`

首次接手或重新梳理已有代码库时，沿真实调用链找出修改入口、可复用的能力和验证方式。技能可独立使用，无需安装其他技能。

默认只读，结果直接在对话中给出。明确要求写入时，可以只更新指定文档，也可以生成项目地图、复用目录和典型实现三份文档。需要为后续 Agent 建立完整上下文时，还会创建或合并 `AGENTS.md`，保留已有人工约定。

### 安装

安装到当前项目

```bash
npx skills add jaceyi/agent-skills --skill onboard-existing-project
```

全局安装

```bash
npx skills add jaceyi/agent-skills --skill onboard-existing-project -g
```

### 使用示例

**只读接手**　`使用 $onboard-existing-project 帮我了解当前仓库，重点追踪订单页的权限、数据流和复用入口。`

**完整交接**　`使用 $onboard-existing-project 为后续 Agent 建立完整的项目上下文，写入项目地图、复用目录、典型实现和 AGENTS.md，保留已有人工约定。`

**增量维护**　`使用 $onboard-existing-project 只更新复用目录中和订单有关的条目，核实真实导出、调用点及限制。`

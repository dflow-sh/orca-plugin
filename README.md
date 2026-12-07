# dFlow for Orca

Orca plugin that registers the dFlow **control plane** MCP server so coding agents can deploy and operate apps.

| | |
| --- | --- |
| MCP URL | `https://api.dflow.sh/mcp` |
| Catalog id | `dflow-sh.dflow` |
| Status | [orca.dev/plugins/dflow-sh/orca-plugin](https://orca.dev/plugins/dflow-sh/orca-plugin) |

This is **not** [dflow-sh/plugin](https://github.com/dflow-sh/plugin) (that package connects agents to **dFlow Cloud** at `https://app.dflow.sh/api/mcp`).

## Install

1. Open [dFlow on Orca Plugins](https://orca.dev/plugins/dflow-sh.dflow?catalog=community) (after the directory lists this release), or search **dFlow** in Settings → Plugins.
2. Install and approve the plugin. It adds an MCP server under **Settings → MCP servers → From plugins**.
3. Enable it for the agents and workspaces that should deploy.
4. Sign in when Orca prompts, or use a workspace token from `dflow tokens:create` as the MCP client requires. Do not put tokens in this repository.

Skills for this control plane live in the public CLI repo: `npx skills add dflow-sh/dflow`. Orca cannot install plugin skills yet; MCP tools are enough for deploy.

## What agents can do

Through MCP: workspaces, projects, environments, `dflow.json` apply, image and GitHub deploys, routes, env and secrets, PostgreSQL / MySQL / MongoDB / Redis, logs, metrics, and operations wait. Destructive tools need a confirmation argument.

Docs: [docs.k8s.dflow.sh](https://docs.k8s.dflow.sh) · CLI install: [dflow-sh/dflow](https://github.com/dflow-sh/dflow)

## Publish notes

Community listing: topic `orca-plugin` + SemVer tag `vX.Y.Z`. No pull request to Orca. See [Add your plugin](https://orca.dev/plugins/add).

## License

[MIT](./LICENSE)

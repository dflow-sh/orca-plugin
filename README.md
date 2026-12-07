# dFlow for Orca

Stage app changes from Orca. You decide what goes live.

This plugin registers the dFlow **control plane** MCP server for agents Orca launches.

| | |
| --- | --- |
| MCP | `https://api.dflow.sh/mcp` |
| Catalog | [orca.dev/plugins/dflow-sh/orca-plugin](https://orca.dev/plugins/dflow-sh/orca-plugin) |
| Install id | `dflow-sh.dflow` |

**Invite-only beta.** You need a dFlow account (or a beta invite) before agents can call the API. This is not [dflow-sh/plugin](https://github.com/dflow-sh/plugin) (Cloud at `app.dflow.sh`).

## Install in Orca

1. Open [dFlow in the plugin directory](https://orca.dev/plugins/dflow-sh.dflow?catalog=community), or **Settings → Plugins → Add plugin → From a Git URL…** and paste `https://github.com/dflow-sh/orca-plugin#v1.0.1`.
2. Review access and install. The plugin adds **dflow** under **Settings → MCP servers → From plugins**.
3. Enable it for the agent or bot that should use dFlow.
4. Sign in when Orca prompts (OAuth on `api.dflow.sh`), or use a workspace token from `dflow tokens:create` if your client asks for a bearer token.
5. Prefer **Ask for approval** on a deploy bot. Keep the `deploy` scope off at consent until you want the agent to ship without a human step.

Optional skills (separate from this plugin — Orca cannot ship skills in a plugin yet):

```bash
npx skills add dflow-sh/dflow
```

## What agents can do

Through MCP: register and join beta, create projects and environments, apply `dflow.json`, stage image and GitHub deploys, set routes, env and secrets, PostgreSQL / MySQL / MongoDB / Redis, logs, metrics, and wait on operations. Destructive tools need a confirmation argument.

## Safe by default

dFlow is built so an agent can stage changes and a person decides what goes live. Do not paste tokens into chat or this repository.

Docs: [docs.k8s.dflow.sh](https://docs.k8s.dflow.sh) · CLI: [dflow-sh/dflow](https://github.com/dflow-sh/dflow)

## License

[MIT](./LICENSE)

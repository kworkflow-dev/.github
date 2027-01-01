# kworkflow

kworkflow runs durable multi-step workflows for [kagent](https://github.com/kagent-dev/kagent)
agents and the people who approve them. You declare a workflow as Kubernetes resources, and
Temporal runs it. A run can start from an event, a schedule, a person's request or an agent,
run agents in steps, ask people to approve, and wait for days.

kworkflow is a proof of concept before 1.0, and its APIs will change. Read
[Limits and security](https://github.com/kworkflow-dev/kworkflow/blob/main/docs/design.md#limits-and-security)
before you run it anywhere real.

## Repositories

| Repository | What you do with it |
|---|---|
| [kworkflow](https://github.com/kworkflow-dev/kworkflow) | Install it, write workflows, and read the design and the docs. |
| [agentevals-scorer](https://github.com/kworkflow-dev/agentevals-scorer) | Run it next to agentevals, so a workflow can gate an agent step on its score against a golden EvalSet. |
| [freehand-kagent](https://github.com/kworkflow-dev/freehand-kagent) | Deploy Microsoft's FreeHand agent harness as a kagent agent. |
| [factories](https://github.com/kworkflow-dev/factories) | Follow the work on ready-made workflows and agents, such as one that takes an issue to a pull request. There is nothing to install yet. |

## Where to start

Follow the [Quickstart](https://github.com/kworkflow-dev/kworkflow#quickstart) in the
kworkflow README to try it on a test cluster. Then read
[`examples/`](https://github.com/kworkflow-dev/kworkflow/tree/main/examples), which has one
scenario in each directory.

## Security

Don't open a public issue about a vulnerability. On the repository's **Security** tab, choose
**Report a vulnerability**. See the
[security policy](https://github.com/kworkflow-dev/kworkflow/blob/main/SECURITY.md).

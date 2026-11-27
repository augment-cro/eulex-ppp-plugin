# eulex-ppp — a Claude Code plugin for the Treatment API test service

EULEX plant protection products: a grower's agent for the Treatment API MCP. It connects
Claude Code to the service and gives it one skill per grower job:

| Skill | Job |
|---|---|
| `eulex-ppp:find-treatment-options` | which products are registered for a crop and a target, with dose, water, pre-harvest interval and limits; the one or two uses to act on in full |
| `eulex-ppp:check-treatments` | whether the sprays a grower made or plans were allowed: the sequence from the grower's words, one conclusion per spray, what the grower must answer, what stays open with the register's words |
| `eulex-ppp:record-treatments` | the electronic record of the treatments (Regulation (EU) 2023/564), with every missing field asked of the grower |

The service gives the agent seven tools: `resolve_term`, `find_treatments`, `get_use`,
`check_sequence`, `explain`, `draft_records` and `report_issue`. The rules every session needs
(the notice, acting for the grower, reading verdicts, genus and crop-group routes, register
texts the service did not judge) arrive with the service's MCP instructions; how to use each
tool is in its description. A skill holds only the workflow of its job.

**What it is not.** The service is a test service whose rules are not signed off
(`rules_not_signed_off`): its results are for evaluation, not a basis for a treatment
decision. Use rules are judged against the mirrored register only. The agent has no judge
of its own: a reading the grower disputes goes to the service's support queue (`report_issue`)
on the grower's yes, and changes no verdict. A check of a season of a dozen sprays answers in
about ten seconds.

## Install

You need a tester key from the operator. The key is never written into a file of the plugin.

**claude.ai** (Customize → Plugins): add the marketplace `augment-cro/eulex-ppp-plugin`,
install `eulex-ppp`, then on its Connectors tab connect `treatment-api`. The service's sign-in
page asks for the key once; claude.ai keeps the grant.

**Claude Code, from the marketplace:**

```
/plugin marketplace add augment-cro/eulex-ppp-plugin
/plugin install eulex-ppp@eulex-ppp
```

Start a new session, open `/mcp`, choose `plugin:eulex-ppp:treatment-api` and authenticate:
the browser opens the same sign-in page. A plugin installed on claude.ai also reaches Claude
Code as a synced plugin.

**Claude Code, from this directory**, for one session, with the key from the environment:

```bash
export TREATMENT_API_KEY=<your key>
claude --plugin-dir <path to this directory>
```

The service is expected at `https://treatment-api-5s5qu3wura-ez.a.run.app/mcp`; for another
host, such as a local container, set `TREATMENT_API_URL` to its `/mcp` URL.

Check that it loaded: `/mcp` lists `plugin:eulex-ppp:treatment-api` as connected with seven
tools, and `/eulex-ppp:check-treatments` is offered. A 401 means the key is missing or revoked.

## Files

- `.claude-plugin/plugin.json`: the manifest.
- `.mcp.json`: one HTTP (streamable) server, `treatment-api`. In this directory it reads
  `TREATMENT_API_URL` (with the Cloud Run URL as default) and sends `X-API-Key:
  ${TREATMENT_API_KEY}`; the copy in the marketplace names the plain URL and sends no header,
  since claude.ai expands no `${...}` and connects through the service's OAuth. Its tools
  appear as `mcp__plugin_eulex-ppp_treatment-api__<tool>`.
- `skills/*/SKILL.md`: the three skills.

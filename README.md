# eulex-ppp — Claude Code plugin for the Treatment API test service

This repository is a Claude Code plugin marketplace with one plugin, `eulex-ppp` (EULEX plant
protection products). The plugin connects Claude Code to the Treatment API test service (the
national registers of plant protection products it serves) through its MCP endpoint, and
gives the agent three skills:

| Skill | Does |
|---|---|
| `eulex-ppp:find-treatment-options` | which products are registered on a crop and against a pest, with dose, interval, number of applications and pre-harvest interval; the one or two to act on in full |
| `eulex-ppp:check-treatments` | whether the sprays you made or plan were allowed: your season checked against the register, with one conclusion per spray, what you must answer, and what stays open with the register's words |
| `eulex-ppp:record-treatments` | the electronic record of your treatments (Regulation (EU) 2023/564), with every missing field asked of you |

**What it is not.** The service is a test service: its results are for evaluation and are
not a basis for a treatment decision. Use rules are judged against the register as mirrored
(emergency authorisations not covered), and the results are information only. The agent never
answers a question for you; a question you cannot answer stays open (`indeterminate`).

## Install

You need a tester key from Augment. You paste it once on the service's sign-in page; it goes
into no file and no environment variable.

**claude.ai** (Customize → Plugins): add this marketplace (`augment-cro/eulex-ppp-plugin`),
install `eulex-ppp`, then open the plugin's Connectors tab and connect `treatment-api`. The
service's sign-in page asks for your key.

**Claude Code:**

```
/plugin marketplace add augment-cro/eulex-ppp-plugin
/plugin install eulex-ppp@eulex-ppp
```

From a shell instead: `claude plugin marketplace add augment-cro/eulex-ppp-plugin`,
then `claude plugin install eulex-ppp@eulex-ppp`. Start a new session (or run
`/reload-plugins`), open `/mcp`, choose `plugin:eulex-ppp:treatment-api` and authenticate; the
browser opens the sign-in page. A plugin installed on claude.ai reaches Claude Code on its own.

Then `/mcp` lists `plugin:eulex-ppp:treatment-api` as connected. Describe your season in your
own words, or start with `/eulex-ppp:check-treatments`.

## Troubleshooting

- `/mcp` shows the server needing authentication, or every call answers 401: sign in again
  (`/mcp`, or Connectors on claude.ai). A revoked key ends its sign-ins too.
- Updates: third-party marketplaces do not update on their own. In Claude Code run
  `/plugin marketplace update eulex-ppp`, then `claude plugin update eulex-ppp@eulex-ppp`
  and start a new session; on claude.ai, sync the marketplace under Customize → Plugins.
- Remove: `claude plugin marketplace remove eulex-ppp` removes the marketplace and its plugin.

The plugin in `plugins/eulex-ppp/` is a copy; it is maintained in Augment's project
repository and synced here.

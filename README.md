# MagicON for Claude

RF module and PCB design engines for Claude. Ask for a transmit chain, a receiver, a T/R
front end, a link budget, a PCB stackup, junction temperature, power-delivery impedance or a
standards check, and Claude gets the answer from a solver and a catalog of real parts, not
from memory.

## What the plugin installs

- **The MagicON MCP server** at `https://api.pcbgenerator.com/mcp/`: 19 read-only tools. No
  account and no API key.
- **The `magicon` skill**: tells Claude which tool computes each figure, never to invent an
  input you did not give, to report parts the catalog cannot supply instead of making them
  up, and to run `check_grounding` on its draft before it answers.

## Install

```
/plugin marketplace add magiccadai/magicon-claude-plugin
/plugin install magicon@magicon
```

## Try it

- "Design a 5.8 GHz, 1 W transmit chain and give me the parts list."
- "Design an X-band receiver and tell me its sensitivity."
- "Solve a stackup for 50 ohm microstrip, then check heat and power delivery."

## Limits

- 30 requests a minute per IP address; over that the server answers HTTP 429.
- No CAD export through MCP. KiCad, ODB++ and Gerber files need a free account at
  [pcbgenerator.com](https://pcbgenerator.com).
- Standards results compare a design with published limits. They are not a certification.

## Links

- Guide: https://pcbgenerator.com/docs/guides/MCP_INTEGRATION/
- How MagicON grounds its numbers: https://pcbgenerator.com/how-we-ground
- Privacy: https://pcbgenerator.com/privacy
- Support: support@pcbgenerator.com

The skill in `skills/magicon/` is copied each week from the live server
(`https://api.pcbgenerator.com/api/mcp-skill/magicon/SKILL.md`) by
`.github/workflows/sync-skill.yml`, so it stays in step with the tools.

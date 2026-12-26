# Paymento plugin for Codex

Agent skills that let Codex integrate [Paymento](https://paymento.io), a non-custodial crypto payment gateway, into any website or app. Customers pay from their wallet straight to the merchant's wallet; Paymento never holds the funds.

| Skill | What it does |
| --- | --- |
| [`paymento-accept-payments`](skills/paymento-accept-payments/SKILL.md) | Integrates Paymento checkout into a backend: payment requests, the gateway redirect, signed IPN callbacks, verification and safe order fulfilment. Node.js reference code (tested), plus Python, PHP and C# building blocks. |

## Install

```bash
codex plugin marketplace add paymento/codex-plugin
```

then install **Paymento** from the Plugins directory, and ask Codex something like *"Add Paymento crypto checkout to this app"*.

## Source of truth

`skills/` and `openapi.json` are copied from [paymento/claude-plugin](https://github.com/paymento/claude-plugin). Change them there, then copy them here; don't edit them in this repository.

## Data handling

The plugin contains an agent skill and documentation only: no MCP server, connector or hooks. It does not read, store or send personal data, and it never reads the user's credentials. Data leaves the machine only through the integration code the skill writes into the merchant's app, which calls Paymento's API with the merchant's own API key at the app's runtime.

## License

[MIT](LICENSE), Copyright (c) 2026 Prokey Technologies Inc. Paymento and the Paymento logo are trademarks of Prokey Technologies Inc. This license does not grant rights to use them.

## Support

- **Docs**: https://docs.paymento.io
- **Email**: support@paymento.io

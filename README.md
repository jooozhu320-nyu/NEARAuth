# NEARAuth

**A new email for every signup, so you always know who shared yours.**

Ever get spam from a company you never signed up with? Somewhere, someone shared your email, and today there's no way to find out who.

NEARAuth gives every signup its own substitute email. Your real address stays private, and if spam ever arrives, the substitute address tells you exactly which company it came from. Every event is recorded in a tamper-evident audit trail anchored to NEAR Protocol.

Built at the **NEAR Private AI Hackathon NYC** (Build City × NEAR Legion), November 2026.

| | |
|---|---|
| 🌐 Live dashboard | https://pauloes-btechs.github.io/NEARAuth/ |
| 📝 Signup test page | https://pauloes-btechs.github.io/NEARAuth/demo/signup.html |
| 🧩 Chrome extension | [`extension/`](extension/) (Manifest V3) |
| 🎬 Demo video | [`demo/demoMas.mp4`](demo/demoMas.mp4) |

## How it works

1. **Sign up with a substitute email.** On any signup form, the NEARAuth extension generates a private email alias and a strong password and fills them in. You press "Create account" yourself; NEARAuth never submits forms.
2. **See who shared it.** Each alias belongs to exactly one company. If the alias you gave Company A starts receiving mail from Company B, NEARAuth flags it with the evidence and a confidence level.
3. **Act on it.** Pause the alias or block the sender, with every step written to a tamper-evident ledger on NEAR, so the record can't be quietly changed later.

## Try it in 2 minutes

1. Open the [live dashboard](https://pauloes-btechs.github.io/NEARAuth/) → **Exposure tracker** → **Simulate exposure**. Company A's alias receives mail from Company B; review the evidence and the recommended actions.
2. Open **Audit ledger** → **Simulate tampering** → **Verify integrity** to see the change caught.
3. Want the full flow? Load the extension (`chrome://extensions` → Developer mode → Load unpacked → `extension/`), open the [signup test page](https://pauloes-btechs.github.io/NEARAuth/demo/signup.html), click the email field → **Generate Private Email**.

No extension? The test page has an in-page preview that runs the same script.

## What works today

NEARAuth is a hackathon prototype. Here is where each piece stands:

| Piece | Status |
|---|---|
| Extension: detect signup forms, fill a private alias and a strong password | ✅ Working, end-to-end tested |
| Encrypted credential vault (AES-256-GCM, auto-lock) | ✅ Working, not yet security-audited |
| Exposure detection: match senders to companies, with evidence and confidence | ✅ Working as a library; the dashboard uses simulated inbound mail |
| Tamper-evident audit trail: SHA-256 commitments, Merkle proofs, anchoring on NEAR Testnet | ✅ Working; contract deployed on Testnet (`nearauth-ledger.testnet`) |
| Real forwarding aliases (SimpleLogin, addy.io) and a sender monitor with optional auto-block | 🟡 Built and tested against mocks; live accounts next |
| Privacy Assistant agent: request → policy → your approval → action → receipt | 🟡 Working in simulation |
| Automatic unsubscribe | 🟡 Decision logic built and tested; requests are prepared but not yet sent, until verified inbound mail headers are available |
| Inbound mail pipeline, notifications, mobile apps | 🔜 On the [roadmap](docs/ROADMAP.md) |

The original repository has the full technical breakdown: [pauloes-btechs/NEARAuth](https://github.com/pauloes-btechs/NEARAuth).

## Team

- **Jo Zhu** — Team Lead. Framed the problem, shaped the product story and led the pitch: explaining a privacy and blockchain product in plain words, so everyone in the room got the problem right away.
- **[Pauloes Berhe](https://github.com/pauloes-btechs)** — built the extension, dashboard, NEAR contract and agent, and the live demo.
- **[janagrit](https://github.com/janagrit)** — built the slow-motion end-to-end demo mode and the demo video.

## Built with

Chrome extension (Manifest V3) · Web Crypto (AES-256-GCM, PBKDF2) · NEAR Protocol (Rust contract on Testnet) · LangGraph.js · Playwright

## For developers

```bash
npm test               # unit tests (Node 20+)
npm run test:e2e       # Playwright browser tests
npm run serve          # http://localhost:8080 (dashboard + demo/signup.html)
npm run build:zip      # downloads/nearauth-extension.zip
(cd agent && npm install && npm run demo)    # Privacy Assistant (simulation), then open /#assistant
(cd contracts/audit-ledger && cargo test)    # NEAR contract tests
```

Docs: [Architecture](docs/ARCHITECTURE.md) · [Agent](agent/README.md) · [NEAR contract](contracts/audit-ledger/README.md) · [Roadmap](docs/ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

MIT — see [LICENSE](LICENSE). Forked from [pauloes-btechs/NEARAuth](https://github.com/pauloes-btechs/NEARAuth).

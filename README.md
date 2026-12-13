<div align="center">

# Claude Code AgentShield Starter 🛡️

[![Use this template](https://img.shields.io/badge/Template-Use_this_Template-00F59B?style=for-the-badge&logo=github)](https://github.com/RitualDev-Lab/claude-code-agentshield-starter/generate)
[![Secured by AgentShield](https://ritualdev.in/badge/secured.svg)](https://ritualdev.in)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue?style=for-the-badge)](LICENSE)
[![Trust Center](https://img.shields.io/badge/Trust-SIG%20Lite%20%2F%20DPDP-00D4FF?style=for-the-badge)](https://ritualdev.in/trust)

> **Turnkey starter repository for Claude Code & Claude Desktop equipped with real-time PreToolUse secret defense hooks, kernel sandboxing, and adversarial leak blocking.**

[Documentation](https://ritualdev.in/docs) • [Interactive Playground](https://ritualdev.in/playground) • [Security Advisories](https://ritualdev.in/advisories) • [Trust Center](https://ritualdev.in/trust)

</div>

### Zero-Friction 30-Second Quickstart (No Clone Required)

- **Supported Platforms & Runtimes:** Node.js `>= 20.0.0` on macOS (Apple Seatbelt kernel enforcement), Linux (Bubblewrap/Landlock defense-in-depth), and Windows (AST command firewall + AppContainer profiles).
- **Run Without Installing vs Project Setup:** Execute once with `npx -y @ritualdev-lab/agentshield ...`, install as a project dependency (`npm install --save-dev @ritualdev-lab/agentshield`), or clone this starter repository.

```bash
npx -y @ritualdev-lab/agentshield init-claude && npx -y @ritualdev-lab/agentshield doctor
# Cut multi-turn Claude Code token bloat (logs, AST skeletons & KV cache) alongside secret defense:
npx -y @ritualdev-lab/ctxguard bench --sample && npx -y @ritualdev-lab/ctxguard init --policy
# Expected output:
# ✓ Wired .claude/settings.json PreToolUse guardrails
# ✓ Sandbox diagnostics passed (Node >= 20, workspace isolation ready)
```

<p align="center">
  <img src="assets/demo.gif" alt="Claude Code AgentShield Starter Demo" width="820" />
</p>

> 7-second terminal demo (see [`assets/demo.tape`](assets/demo.tape)): Installing `PreToolUse` defense hooks and verifying OS sandbox isolation.

### Hard Benchmarks: Before vs After

| Claude Code Security Check | Default `Claude Code` | With `AgentShield` Starter | Measured Impact |
| :--- | :---: | :---: | :---: |
| **`cat .env` via Bash tool** | Reads plaintext keys | **Blocked at `PreToolUse` hook** | **0 keys reach model context** |
| **Sandbox diagnostics (`doctor`)** | Unverified host shell | **Seatbelt / Bubblewrap / AppContainer checked** | **Strict workspace jail enforced** |
| **Audit evidence** | Ephemeral terminal log | **Local HMAC-SHA256 signed ledger** | **Tamper-evident forensic trail** |


---

> **Canonical Consolidated Example Notice**: This starter template is now maintained canonically inside [`RitualDev-Lab/AgentShield/examples/claude-code-starter`](https://github.com/RitualDev-Lab/AgentShield/tree/main/examples/claude-code-starter).  
> You can also boot the full 3-layer defense stack (AgentShield + DBShield + SkillPrism) declaratively using [`ritual.policy.yaml`](https://github.com/RitualDev-Lab/AgentShield/blob/main/examples/ritual.policy.yaml):
> ```bash
> npx @ritualdev-lab/agentshield up --config ritual.policy.yaml
> ```

---

## ⚡ What is this?

When autonomous coding agents (Claude Code, Cursor, Windsurf) run shell commands or inspect directories, untrusted model outputs or adversarial prompt injection payloads can trick them into exfiltrating credentials (`cat .env`, `cat /proc/self/environ`, or `printenv`).

This repository is **pre-configured with AgentShield PreToolUse hooks**. Every command Claude Code runs is dynamically intercepted:
1. Syscalls accessing `/proc/*/environ` or SSH keys are blocked.
2. Credentials and API keys in stdout/stderr are masked into `[REDACTED_SECRET]` tokens.
3. Unapproved network egress is prevented with strict CIDR filtering.

---

## 🚀 1-Click Quickstart

### 1. Click "Use this template"
Click the green **[Use this template](https://github.com/RitualDev-Lab/claude-code-agentshield-starter/generate)** button above to create your own secure agent workspace.

### 2. Clone & Inspect Hook Configuration
```bash
git clone https://github.com/YOUR_ORG/YOUR_REPO.git
cd YOUR_REPO
```

The `.claude/config.json` hook is already wired up:
```json
{
  "hooks": {
    "PreToolUse": "npx @ritualdev-lab/agentshield exec \"$TOOL_COMMAND\""
  }
}
```

### 3. Test Adversarial Redaction
Run an adversarial process probe command wrapped in the AgentShield defense kernel:
```bash
npm run test:adversarial
```
You will observe that all volatile environment variables are masked with zero leaked secrets.

---

## 🛡️ Repository Structure

```
├── .claude/
│   └── config.json          # PreToolUse hook configuration for Claude Code
├── .agentshield.json        # Sandboxing profile, redaction rules, and egress CIDRs
├── .env.example             # Safe template for local credentials
├── src/
│   └── demo-tool.js         # Example tool demonstrating zero-leak output
├── test/
│   └── verify-defense.test.js # Automated verification test suite
└── .github/workflows/
    └── verify-defense.yml   # CI PR security gate blocking leaked secrets
```

---

## 📄 License & Responsible Disclosure

- Licensed under **Apache-2.0**.
- Coordinated Vulnerability Disclosure: [security@ritualdev.in](mailto:security@ritualdev.in) (SLA < 24h).
- Maintained by [RitualDev Studio](https://ritualdev.in).

---

---

## 💖 Sponsor & Support

If you find this project valuable, consider supporting our open-source development:

[![Sponsor on Dodo Payments](https://img.shields.io/badge/Sponsor_via_Dodo-Payments-8b5cf6?style=for-the-badge&logo=shield&logoColor=white)](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
[![Interactive Donation Portal](https://img.shields.io/badge/Donation_Portal-Cards%20%7C%20UPI%20%7C%20Apple%20Pay-ff5964?style=for-the-badge&logo=heart&logoColor=white)](https://ritualdev.in/donate)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-RitualDev--Lab-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/RitualDev-Lab)

- [**⚡ 1-Click Dodo Payments Checkout**](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
- [**🎁 Interactive Donation Portal**](https://ritualdev.in/donate)
- [**❤️ GitHub Sponsors**](https://github.com/sponsors/RitualDev-Lab)

---

## 🛡️ Community & Governance
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Accessibility Statement](ACCESSIBILITY.md)
- [License](LICENSE)

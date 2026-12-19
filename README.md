# Agentic AI Threat Matrix

An interactive matrix of how adversaries attack **AI agents**, from reconnaissance to impact. It maps techniques to **MITRE ATLAS** and the **OWASP Top 10 for Agentic Applications (2026)**, links each one to real-world case studies, and gives practical detection ideas and mitigations. A built-in **coverage tracker** lets security teams assess their own defenses technique by technique.

![Agentic AI Threat Matrix](docs/screenshot-matrix.png)

## Why

AI agents don't just generate text. They read untrusted content, hold credentials, remember things across sessions and call real tools: email, file systems, APIs and shells. That creates attack paths traditional threat models miss. An attacker can plant instructions in a document and let the agent's own approved tools do the rest.

Defenders need to see this attack surface the way they see traditional intrusions: as a sequence of tactics, with concrete techniques, real examples and controls. This project puts that view in one place and makes it practical for SOC, CTI and detection teams.

## Features

- **ATLAS matrix view**: 34 agent-relevant techniques across 13 tactics, from Reconnaissance to Impact
- **OWASP view**: the same techniques grouped under the ten OWASP agentic risks (ASI01–ASI10)
- **Technique detail**: what it is, why it matters for agents specifically, OWASP mapping, real-world case studies, detection ideas and mitigations
- **26 real-world case studies** from MITRE ATLAS, including EchoLeak (M365 Copilot), MCP tool poisoning, ChatGPT memory attacks and destructive coding agents
- **Coverage mode**: mark each technique Covered, Partial or Gap, add notes such as rule names or owners, and see an overall coverage score
- **Export and import**: CSV for reporting, JSON to save or share an assessment
- **Search and filters** by keyword, OWASP risk, or techniques with real-world cases
- **No backend, no dependencies.** Coverage data stays in your browser.

![Technique detail](docs/screenshot-detail.png)

## How to use it

**As a threat reference.** Browse the matrix to understand how an attack on an agent unfolds. Each technique explains why it's different when the target is an agent rather than a person or a server.

**As a coverage assessment.** Switch to **Coverage** mode and walk through the matrix with your detection or platform team. Mark each technique for your environment and record the control or detection rule that covers it. Export the result to brief leadership on where the gaps are.

**As a threat modeling aid.** Before deploying a new agent, filter by the OWASP risks that apply to its design. For example, an agent with memory should be checked against ASI06 (Memory & Context Poisoning). Then confirm each mitigation is in place.

## Methodology and sources

- **Technique and case study IDs** come from the [MITRE ATLAS](https://atlas.mitre.org/) data release 2026.07. Each ID links to its ATLAS page.
- **Tactic placement** is this project's analytic judgment. ATLAS techniques can serve more than one tactic, and each technique appears in the column where it most often shows up in agent attacks.
- **OWASP mappings** connect each technique to the risks in the [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-application) (published December 2025) that it most directly enables.
- **Descriptions, "why it matters", detection ideas and mitigations** are original to this project. They are written to be practical for defenders, not copied from either framework.
- Technique names follow ATLAS. Where a parenthetical was added for clarity, such as *AI Agent (as C2 Channel)*, it reflects this project's interpretation.

This project is not affiliated with or endorsed by MITRE or OWASP.

## Data format

All content lives in [`data.js`](data.js), separate from the app, so it's easy to review and extend. Each technique looks like this:

```js
{
  id: 'AML.T0110',
  name: 'AI Agent Tool Poisoning',
  tactic: 'AML.TA0007',
  desc: '…',
  why: '…',
  detect: ['…'],
  mitigate: ['…'],
  owasp: ['ASI04', 'ASI02'],
  cases: ['AML.CS0054', 'AML.CS0045'],
}
```

To add a technique or case study, add an entry to `TECHNIQUES` or `CASES`. The matrix, filters, OWASP view and stats update automatically.

## Hosting on GitHub Pages

1. Go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. The site will be live at `https://<your-username>.github.io/agentic-ai-threat-matrix/`.

## Roadmap

- Map each technique to related MITRE ATT&CK techniques for SOC teams who work in ATT&CK
- Add sample detection logic (Sigma-style) for the most common techniques
- Add an MCP-specific view covering tool poisoning, rug pulls, credential exposure and data exfiltration
- Keep pace with new ATLAS releases and case studies

## License

[MIT](LICENSE)

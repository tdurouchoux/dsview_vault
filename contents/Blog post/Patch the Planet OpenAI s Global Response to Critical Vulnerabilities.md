---
already_read: false
date: '2026-12-01'
link: https://openai.com/fr-FR/index/coordinated-disclosure-of-critical-vulnerabilities/
read_priority: 3
relevance: 0
source: Alpha Signal
tags:
- AI_regulation
type: Content
upload_date: '2026-12-01'
---

https://openai.com/fr-FR/index/coordinated-disclosure-of-critical-vulnerabilities/

## Summary

OpenAI’s *Patch the Planet* initiative coordinated a global response to critical PHP vulnerabilities discovered via AI (GPT-5.6 Sol) and independent research, highlighting AI’s dual role in uncovering and potentially exploiting high-impact security flaws.

**Key vulnerabilities and impact**
- Critical flaws in PHP (a widely used open-source web language) were identified by OpenAI’s AI and Wiz, with fixes led by PHP maintainers.
- The scale and severity of these vulnerabilities make them among the most consequential in recent years, with potential internet-wide impact.

**AI’s role in security**
- AI (e.g., GPT-5.6 Sol) detected vulnerabilities before attackers, giving defenders a window to prepare patches and protections.
- OpenAI committed $1B to subsidize *Daybreak* access for frontline defenders (e.g., under-resourced critical service providers).

**Response framework**
- **Coordination**: Collaborated with PHP maintainers, Cloudflare, Wiz, and public agencies (e.g., CISA, White House’s Super Intelligence Force) to test fixes, prepare mitigations, and align on disclosure.
- **5-step process**:
  - Confirm and patch upstream (with adversarial testing using advanced models).
  - Allow affected organizations time to act (selective pre-disclosure).
  - Coordinate with public partners (e.g., CISA) to protect critical systems.
  - Prepare updates for dependent products/services.
  - Publish recommendations and support deployment (e.g., PHP version checker via Codex).
- **Patch the Planet portal**: Centralizes disclosures, official fixes, and mitigation guidance (e.g., WAF rules, temporary workarounds).

**Empowering maintainers**
- Provides funding, access to advanced models (e.g., Codex for open source), and engineering support to small maintenance teams.
- Supports projects like the Rust Foundation to improve long-term software security.

**Building safer software**
- AI can assist in:
  - Secure-by-default coding (e.g., safer defaults, library usage).
  - Memory-safe migrations (e.g., from C to Rust) to eliminate entire bug classes.
  - Formal verification for critical components.
  - Strengthening sandboxing for untrusted inputs (e.g., files, media).

**Open questions for refinement**
- Disclosure timelines: Balancing prep time for defenders vs. risk of leaks.
- Emergency patching: Should governments/operators exploit vulnerabilities to patch unmanaged systems?
- Early warnings: Who should be notified pre-disclosure, and how to stage alerts?
- Downstream fixes: How to backport patches or secure unmaintained versions.
- Seeks feedback from maintainers, researchers, and incident responders to improve the framework.

## Links

- [Patch the Planet Initiative by OpenAI](https://patchtheplanet.org) : A dedicated page for the Patch the Planet initiative, which outlines OpenAI's coordinated disclosure of critical vulnerabilities, including the PHP vulnerabilities discovered using advanced AI models. It provides access to public disclosures, recommendations, and technical research for affected systems.
- [CISA Prioritizing Security Updates Based on Risk](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) : A directive from the Cybersecurity and Infrastructure Security Agency (CISA) on prioritizing security updates based on risk, relevant for organizations managing critical infrastructure and services affected by vulnerabilities like those in PHP.
- [Rust Foundation Welcomes OpenAI as Platinum Member](https://rustfoundation.org/media/rust-foundation-welcomes-openai-as-platinum-member-announces-donation-to-rust-project/) : An announcement about OpenAI's partnership with the Rust Foundation, including a donation to support the Rust project, highlighting OpenAI's investment in safer software foundations.
- [PHP Vulnerability Checker by OpenAI (Codex Skill)](https://chatgpt.com/codex/) : A PHP version checker tool provided as a Codex skill to help operators identify potentially vulnerable PHP versions and determine necessary updates, as part of OpenAI's response to critical PHP vulnerabilities.
- [Trail of Bits Patch the Planet Application](https://trailofbits.com/patch-the-planet/#apply) : A page by Trail of Bits detailing how to apply for support under the Patch the Planet initiative, which aims to assist open-source maintainers in addressing critical vulnerabilities.


## Topics

![[topics/Concept/Secure by design practices]]

![[topics/Concept/Vulnerability disclosure processes]]

![[topics/Model/GPT 5]]

![[topics/Tool/Codex]]

![[topics/Platform/Daybreak]]

![[topics/Concept/Memory Safe Languages]]

![[topics/Concept/Formal Verification]]
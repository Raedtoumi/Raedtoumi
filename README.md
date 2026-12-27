# Hi, I'm Raed Toumi 👋

### GRC Engineer · vCISO · Compliance-as-Code · Tunisia 🇹🇳

> *"A control that isn't automated isn't a control. It's a hope."*

---

## 🧑‍💻 About Me

I'm a **GRC Engineer and former CISO** (Tunisian Armed Forces, 7 years) now focused on the intersection of **infrastructure engineering and compliance automation**. I build systems where security controls are enforced by code — not by auditors with spreadsheets.

My background spans military cybersecurity operations, ISO 27001 implementation, risk management, and cloud-native GRC engineering. Currently pursuing an **M2 in Cybersecurity & Industry 4.0** at Faculté des Sciences de Sfax.

---

## 🏆 Certifications

| Certification | Issuer | Level |
|---|---|---|
| **CGE-P** — Certified GRC Engineer Practitioner | GRC Engineering Club | Practitioner |
| **CGE-F** — Certified GRC Engineer Foundations | GRC Engineering Club | Foundations |

---

## 🛠️ What I Build

```
Compliance Problem          →    Engineering Solution
─────────────────────────────────────────────────────
"Did we enforce CC6.1?"     →    OPA policy + Conftest gate in CI
"Is our audit trail valid?" →    Cosign-signed evidence in S3 Object Lock
"Are controls documented?"  →    OSCAL 1.1.2 component-definition.json
"Who approved this change?" →    GitHub branch protection + CODEOWNERS
```

---

## 🚀 Featured Projects

### [`cgep-capstone`](https://github.com/Raedtoumi/cgep-capstone) — SOC 2 TSC 2017 Compliance Portfolio
> CGE-P certification capstone. Full 4-layer IaC compliance system.
- **Terraform** baseline (KMS CMK + S3 Object Lock vault + CloudTrail) + workload module
- **OPA/Conftest** policy suite — 5 controls, 15 unit tests, fail-closed CI gate
- **GitHub Actions** 5-step pipeline: Plan → Policy → Apply → Sign → Vault
- **Cosign** keyless signing via GitHub OIDC → Sigstore/Rekor
- **OSCAL 1.1.2** component definition + 5-page design write-up

### [`grc-simple`](https://github.com/Raedtoumi/grc-simple) — NIST 800-53 + ISO 27001 Policy-as-Code
> Automated compliance gate for NIST 800-53 and ISO 27001 controls. 25/25 OPA tests passing.

### [`iso27001-policies-as-code`](https://github.com/Raedtoumi/iso27001-policies-as-code)
> ISO 27001:2022 implementation plan expressed as OPA policies.

---

## 🧰 Tech Stack

**GRC & Compliance**
`SOC 2 TSC` `ISO 27001` `NIST 800-53` `OSCAL 1.1.2` `Risk Management`

**Policy-as-Code**
`OPA` `Rego` `Conftest` `Open Policy Agent`

**Infrastructure**
`Terraform` `AWS` `S3 Object Lock` `KMS` `CloudTrail` `IAM`

**Security Engineering**
`Cosign` `Sigstore` `Keyless Signing` `GitHub Actions` `CI/CD`

**Languages**
`HCL` `Rego` `Python` `Bash`

---

## 📊 GitHub Stats

![Raed's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Raedtoumi&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=f0a500&icon_color=f0a500)

---

## 📫 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Raed%20Toumi-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/raed-toumi-b59a56178/)
[![GitHub](https://img.shields.io/badge/GitHub-Raedtoumi-181717?style=flat&logo=github)](https://github.com/Raedtoumi)

---

*Open to GRC Engineering, DevSecOps, and vCISO opportunities — remote or hybrid.*

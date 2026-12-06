# secure-ai-platform

**Securing the platforms AI runs on, one lab a week, explained in plain English.**

I'm Adebowale Adesanya, a DevSecOps lead. Through 2027 I'm building a small AI inference platform on Kubernetes, then securing it layer by layer, and writing up every step so that people new to the field can follow along.

Each week:
- 🧪 **a lab** in this repo, built and tested by me, with every command explained
- ✍️ **a write-up** on Medium
- 📊 **a LinkedIn carousel** summarising it

**The rule: I only teach what I've actually built.** Each lab covers the common sticking points, so beginners don't get stuck.

---

## The three tracks

| Track | What it covers |
|---|---|
| **DevSecOps** | secure pipelines: secrets scanning, image scanning, signing, policy as code |
| **AI infrastructure security** | GPUs, model serving, container escapes, agent security |
| **Compliance** | mapping the platform to SOC 2, ISO 27001, the EU AI Act and the CRA |

---

## Labs

| # | Lab | Status |
|---|---|---|
| 01 | [Kubernetes in plain English, and why AI runs on it](./labs/01-kubernetes-basics/) | ✅ |
| 02 | What a GPU server actually is | 🔜 |
| 03 | GPUs on Kubernetes: from the device plugin to DRA | 🔜 |
| 04 | Training vs inference, and how GPU clouds make money | 🔜 |

---

## Ground rules for this repo

- **No secrets, ever.** Kubeconfigs, keys and tokens are blocked by [`.gitignore`](./.gitignore), and every lab is checked before pushing.
- **No exploit code.** For vulnerability topics, I explain the flaw, the fix and how to detect it, never a working attack.
- **Labs run in an isolated environment**: a private network, no public IP, IAP-only access, and a zero-permission machine identity. Lab 01 shows how.

---

## Follow along

- LinkedIn: _add your profile link_
- Medium: [Lab 01 write-up](https://medium.com/@adebowale.devsecops/i-built-a-kubernetes-cluster-ran-an-ai-model-on-it-then-broke-it-on-purpose-b0e0dc37156a)

Feedback and corrections are welcome. Open an issue.

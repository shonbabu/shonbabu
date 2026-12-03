<!-- ═══════════ HEADER (self-hosted animated SVG, no external service) ═══════════ -->
<p align="center">
  <img src="./assets/header.svg" alt="Shon Babu - AI, Embedded, Security Engineer and Researcher" width="100%" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=shonbabu&amp;label=Profile%20Views&amp;color=1f6feb&amp;style=for-the-badge" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/shonbabu?style=for-the-badge&amp;logo=github&amp;color=1f6feb" alt="Followers" />
  <img src="https://img.shields.io/badge/CVEs%20Published-7-d73a49?style=for-the-badge&amp;logo=hackthebox&amp;logoColor=white" alt="CVEs" />
  <img src="https://img.shields.io/badge/GitHub%20Advisories-2-8957e5?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Advisories" />
</p>

<p align="center">
  <a href="https://github.com/shonbabu"><img src="https://img.shields.io/badge/Main-@shonbabu-0D1117?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Main account" /></a>
  <a href="https://github.com/sb24CK"><img src="https://img.shields.io/badge/Sub%20Account-@sb24CK-0D1117?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Sub account" /></a>
</p>

---

## 🧠 Building Intelligence at the Edge

```c
/* shon_babu.c: who am I? */
typedef struct {
    const char *role[3];
    const char *focus[3];
    const char *mission;
} Engineer;

Engineer shon = {
    .role    = { "AI Engineer", "Embedded Engineer", "Security Researcher" },
    .focus   = { "TinyML and Computer Vision", "RTOS and Firmware", "Vulnerability Research" },
    .mission = "Squeeze Transformers onto ARM Cortex-M. Break things responsibly. Report them."
};
```

I work at the intersection of **Artificial Intelligence**, **Embedded Systems** and **Security**. I don't just write algorithms. I squeeze them into tiny microchips to make the physical world smarter, then I try to break the software around them so it ships safer.

| | |
| :-- | :-- |
| ⚡ **Focus** | TinyML, Computer Vision, Real-Time Operating Systems, Vulnerability Research |
| 🛠️ **Current Mission** | Optimizing Transformer models for ARM Cortex-M microcontrollers |
| 🔭 **Latest Project** | [Gesture Recognition Firmware](https://github.com/shonbabu/link-to-repo) |
| 🛡️ **Security** | Responsible disclosure across AI frameworks, infrastructure and open-source tooling |
| 🌐 **Accounts** | Main: [@shonbabu](https://github.com/shonbabu) · Sub: [@sb24CK](https://github.com/sb24CK) |

---

## 🛡️ Security Research

<p align="center">
  <img src="./assets/stats.svg" alt="Security research highlights" width="100%" />
</p>

> *Finding the bug is half the job. Getting it fixed, assigned and published is the other half.*

### 🔖 Published CVEs

| CVE ID | Software & Component | Vulnerability Summary | Severity | Published |
| :-- | :-- | :-- | :--: | :--: |
| [**CVE-2026-59345**](https://spring.io/security/cve-2026-59345) | **Spring AI** · `ExtractedTextFormatter` | Backtracking regex recursion when collapsing blank lines in untrusted documents exhausts the thread stack (`StackOverflowError`), causing denial of service. | ![High](https://img.shields.io/badge/HIGH-7.5-orange?style=flat-square)<br/>CVSS 3.1 | Nov 19, 2026 |
| [**CVE-2026-59339**](https://spring.io/security/cve-2026-59339) | **Spring AI** · `FilterExpressionTextParser` | Uncontrolled recursion in the ANTLR4 filter expression parser triggers a `StackOverflowError` denial of service on deeply nested expressions. | ![High](https://img.shields.io/badge/HIGH-7.5-orange?style=flat-square)<br/>CVSS 3.1 | Nov 19, 2026 |
| [**CVE-2026-115448**](https://www.cve.org/CVERecord?id=CVE-2026-115448) | **Apache ZooKeeper** | Unbounded recursion during snapshot serialization of deeply nested znodes crashes the snapshot thread and leaves servers unrecoverable across restarts. | ![High](https://img.shields.io/badge/HIGH-8.7-orange?style=flat-square)<br/>CVSS 4.0 | Nov 4, 2026 |
| [**CVE-2026-101296**](https://www.cve.org/CVERecord?id=CVE-2026-101296) | **Apache Tomcat** · `JNDIRealm` | Bind credential validation fails open when `JNDIRealm` uses non-GSSAPI SASL mechanisms, allowing authentication bypass. | ![Important](https://img.shields.io/badge/IMPORTANT-HIGH-orange?style=flat-square) | Oct 20, 2026 |
| [**CVE-2026-121716**](https://www.cve.org/CVERecord?id=CVE-2026-121716) | **fzf** · `bin/fzf-tmux` | `fzf-tmux` does not validate attached `-l` / `-u` layout values before Bash arithmetic expansion, so command substitution in a crafted operand runs as the invoking user (CWE-78). Popup geometry options can also inject extra tmux flags. Fixed in **0.74.5**. | ![High](https://img.shields.io/badge/HIGH-7.0-orange?style=flat-square)<br/>CVSS 3.1 | Nov 17, 2026 |
| [**CVE-2026-121717**](https://www.cve.org/CVERecord?id=CVE-2026-121717) | **fzf** · zsh completion | `_fzf_feed_fifo` creates a FIFO at a predictable shared path (`${TMPDIR:-/tmp}/fzf-complete-fifo-$$`). A local attacker can pre-create a symlink or FIFO to overwrite a victim-writable file, disclose completion candidates or block completion. Fixed in **0.74.5**. | ![Published](https://img.shields.io/badge/PUBLISHED-1f6feb?style=flat-square)<br/>Local · Insecure temp file | Nov 17, 2026 |
| [**CVE-2026-115622**](https://www.cve.org/CVERecord?id=CVE-2026-115622) · [Red Hat](https://access.redhat.com/security/cve/CVE-2026-115622) | **Ansible** · `ansible-core` | Values passed to a module's `warn()` / `deprecate()` are printed in cleartext even when the task is marked `no_log: true`, because the `warnings` and `deprecations` keys stay in the result allow-list. Secrets can leak into terminal output and CI logs (CWE-532). Affects 2.19.0 up to, but not including, 2.22.0. | ![Medium](https://img.shields.io/badge/MEDIUM-5.5-yellow?style=flat-square)<br/>CVSS 3.1 | Nov 18, 2026 |

> Researcher credits for the Ansible CVE will sync once the Red Hat CVE page is updated.

### 📣 GitHub Security Advisories

| Advisory | Project | Summary | Severity | Published |
| :-- | :-- | :-- | :--: | :--: |
| [**GHSA-rxqj-ww48-x5fv**](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-rxqj-ww48-x5fv) | **nginx-ui** · `TestHealthCheck` | `POST /api/site_navigation/test_health_check/:id` was an authenticated SSRF primitive with a response-body substring oracle, reachable with write-scope service tokens that cannot complete step-up (CWE-918). Fixed in **v2.9.0**. | ![High](https://img.shields.io/badge/HIGH-7.7-orange?style=flat-square)<br/>CVSS 3.1 | Oct 22, 2026 |
| [**GHSA-r7jh-phfh-fm3q**](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-r7jh-phfh-fm3q) | **nginx-ui** | Published security advisory. Open the link for the full write-up. | ![Published](https://img.shields.io/badge/PUBLISHED-1f6feb?style=flat-square) | 2026 |

---

## 💻 The Tech Stack

| **Domain** | **Tools & Technologies** |
| :--- | :--- |
| **🧠 Artificial Intelligence** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) |
| **🔌 Embedded Systems** | ![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white) ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2C3E50?style=for-the-badge) |
| **🚀 Edge Deployment** | ![TFLite](https://img.shields.io/badge/TFLite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005AD4?style=for-the-badge&logo=onnx&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) |
| **🛡️ Security Research** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white) ![Fuzzing](https://img.shields.io/badge/Fuzzing-Research-d73a49?style=for-the-badge) ![CVE](https://img.shields.io/badge/CVE-Disclosure-b60205?style=for-the-badge) |

---

## 📊 GitHub Stats

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=shonbabu&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117" alt="GitHub Stats" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shonbabu&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=shonbabu&amp;theme=tokyonight&amp;hide_border=true&amp;background=0D1117" alt="Streak" />
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/2ea043/shonbabu" alt="Contribution chart" />
</p>

---

## 🤝 Connect

<p align="center">
  <a href="https://github.com/shonbabu"><img src="https://img.shields.io/badge/GitHub-shonbabu-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="shonbabu" /></a>
  <a href="https://github.com/sb24CK"><img src="https://img.shields.io/badge/GitHub-sb24CK-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="sb24CK" /></a>
  <!-- <a href="https://linkedin.com/in/YOUR-ID"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a> -->
</p>

<p align="center"><i>"Security is not a feature. It's a property of how you build."</i></p>

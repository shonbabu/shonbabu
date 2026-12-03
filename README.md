<!-- ═══════════════ HEADER ═══════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=230&section=header&text=Shon%20Babu&fontSize=70&fontColor=00FF41&fontAlignY=36&animation=fadeIn&desc=AI%20%C2%B7%20Embedded%20%C2%B7%20Security%20Engineer%20%26%20Researcher&descSize=20&descAlignY=58&descColor=C9D1D9" alt="header" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=26&pause=1000&color=00FF41&center=true&vCenter=true&width=850&height=60&lines=Initializing+AI+Kernel...;Building+Neural+Networks+for+Tiny+Chips;Deploying+Intelligence+to+the+Edge;Hunting+Vulnerabilities+%7C+Publishing+CVEs;AI+%2F+Embedded+%2F+Security+Researcher" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=shonbabu&label=Profile%20Views&color=00FF41&style=for-the-badge&labelColor=0D1117" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/shonbabu?style=for-the-badge&logo=github&color=00FF41&labelColor=0D1117" alt="Followers" />
  <img src="https://img.shields.io/badge/CVEs%20Published-8-ff3b3b?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=0D1117" alt="CVEs" />
</p>

<p align="center">
  <a href="https://github.com/shonbabu"><img src="https://img.shields.io/badge/Main-@shonbabu-0D1117?style=for-the-badge&logo=github&logoColor=00FF41" alt="Main account" /></a>
  <a href="https://github.com/sb24CK"><img src="https://img.shields.io/badge/Sub%20Account-@sb24CK-0D1117?style=for-the-badge&logo=github&logoColor=ff3b3b" alt="Sub account" /></a>
</p>

---

## 🧠 Building Intelligence at the Edge

```c
/* shon_babu.c — who am I? */
typedef struct {
    const char *role[3];
    const char *focus[3];
    const char *mission;
} Engineer;

Engineer shon = {
    .role    = { "AI Engineer", "Embedded Engineer", "Security Researcher" },
    .focus   = { "TinyML & Computer Vision", "RTOS & Firmware", "Vulnerability Research" },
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

## 🛡️ Security Research & Disclosed CVEs

> *Finding the bug is half the job. Getting it fixed, assigned and published is the other half.*

<div align="center">

| CVE ID | Software & Component | Vulnerability Summary | Severity | Published |
| :-- | :-- | :-- | :--: | :--: |
| [**CVE-2026-59345**](https://spring.io/security/cve-2026-59345) | **Spring AI** · `ExtractedTextFormatter` | Backtracking regex recursion when collapsing blank lines in untrusted documents exhausts the thread stack (`StackOverflowError`), causing denial of service. | ![High](https://img.shields.io/badge/HIGH-7.5-orange?style=flat-square) <br/> CVSS 3.1 | Nov 19, 2026 |
| [**CVE-2026-59339**](https://spring.io/security/cve-2026-59339) | **Spring AI** · `FilterExpressionTextParser` | Uncontrolled recursion in the ANTLR4 filter expression parser triggers a `StackOverflowError` denial of service on deeply nested expressions. | ![High](https://img.shields.io/badge/HIGH-7.5-orange?style=flat-square) <br/> CVSS 3.1 | Nov 19, 2026 |
| [**CVE-2026-115448**](https://www.cve.org/CVERecord?id=CVE-2026-115448) | **Apache ZooKeeper** | Unbounded recursion during snapshot serialization of deeply nested znodes crashes the snapshot thread and leaves servers unrecoverable across restarts. | ![High](https://img.shields.io/badge/HIGH-8.7-orange?style=flat-square) <br/> CVSS 4.0 | Nov 4, 2026 |
| [**CVE-2026-101296**](https://www.cve.org/CVERecord?id=CVE-2026-101296) | **Apache Tomcat** · `JNDIRealm` | Bind credential validation fails open when `JNDIRealm` uses non-GSSAPI SASL mechanisms, allowing authentication bypass. | ![Important](https://img.shields.io/badge/IMPORTANT-HIGH-orange?style=flat-square) | Oct 20, 2026 |
| [**CVE-2026-121716**](https://www.cve.org/CVERecord?id=CVE-2026-121716) | **fzf** | Officially published. | ![Published](https://img.shields.io/badge/PUBLISHED-00FF41?style=flat-square) | 2026 |
| [**CVE-2026-121717**](https://www.cve.org/CVERecord?id=CVE-2026-121717) | **fzf** | Officially published. | ![Published](https://img.shields.io/badge/PUBLISHED-00FF41?style=flat-square) | 2026 |
| [**CVE-2026-115622**](https://www.cve.org/CVERecord?id=CVE-2026-115622) · [Red Hat](https://access.redhat.com/security/cve/CVE-2026-115622) | **Ansible** | Officially published. Researcher credits will sync once the Red Hat CVE page updates. | ![Published](https://img.shields.io/badge/PUBLISHED-00FF41?style=flat-square) | 2026 |

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Recursion%20%2F%20DoS-Spring%20AI%20%C2%B7%20ZooKeeper-ff3b3b?style=for-the-badge&labelColor=0D1117" />
  <img src="https://img.shields.io/badge/Auth%20Bypass-Tomcat-ff8c00?style=for-the-badge&labelColor=0D1117" />
  <img src="https://img.shields.io/badge/Tooling-fzf%20%C2%B7%20Ansible-00FF41?style=for-the-badge&labelColor=0D1117" />
</p>

---

## 💻 The Tech Stack

<div align="center">

| **Domain** | **Tools & Technologies** |
| :--- | :--- |
| **🧠 Artificial Intelligence** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) |
| **🔌 Embedded Systems** | ![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white) ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2C3E50?style=for-the-badge) |
| **🚀 Edge Deployment** | ![TFLite](https://img.shields.io/badge/TFLite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005AD4?style=for-the-badge&logo=onnx&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) |
| **🛡️ Security Research** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white) ![Fuzzing](https://img.shields.io/badge/Fuzzing-Research-ff3b3b?style=for-the-badge) ![CVE](https://img.shields.io/badge/CVE-Disclosure-red?style=for-the-badge) |

</div>

---

## 📊 GitHub Stats

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=shonbabu&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00FF41&icon_color=00FF41" alt="GitHub Stats" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shonbabu&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00FF41" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=shonbabu&theme=tokyonight&hide_border=true&background=0D1117&ring=00FF41&fire=00FF41&currStreakLabel=00FF41" alt="Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=shonbabu&bg_color=0D1117&color=00FF41&line=00FF41&point=FFFFFF&area=true&area_color=00FF41&hide_border=true" alt="Activity graph" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=shonbabu&theme=onedark&no-frame=true&no-bg=true&margin-w=12&row=1&column=7" alt="Trophies" />
</p>

---

## 🤝 Connect

<p align="center">
  <a href="https://github.com/shonbabu"><img src="https://img.shields.io/badge/GitHub-shonbabu-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://github.com/sb24CK"><img src="https://img.shields.io/badge/GitHub-sb24CK-181717?style=for-the-badge&logo=github&logoColor=00FF41" /></a>
  <!-- Add your own links below -->
  <!-- <a href="https://linkedin.com/in/YOUR-ID"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a> -->
  <!-- <a href="https://twitter.com/YOUR-ID"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a> -->
</p>

<p align="center"><i>"Security is not a feature. It's a property of how you build."</i></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" alt="footer" />
</p>

# Empirical Evaluation of Static IaC Security Scanners & Automated Remediation Pipelines

> **MTech Minor Project (1st Semester)**  
> **Institution:** Maulana Azad National Institute of Technology (MANIT), Bhopal  
> **Department:** Computer Science & Engineering (Software Engineering)  
> **Research Guide:** Dr. Jithendra Kumar  

---

## 📌 Abstract & Motivation

Infrastructure-as-Code (IaC) frameworks like Terraform enable rapid cloud provisioning, yet static misconfigurations frequently introduce critical security vulnerabilities (e.g., public storage exposure, disabled encryption, overly permissive network rules) and runtime configuration drift. While multiple open-source static analysis tools exist, practitioners lack empirical clarity on how these scanners compare across raw declarative configurations versus resolved execution plans, as well as how safely detected flaws can be auto-remediated.

This repository contains the benchmark dataset, multi-scanner orchestration harness, and automated drift/remediation evaluation suite built to empirically measure scanner accuracy, execution overhead, and patch safety across multi-cloud Terraform deployments.

---

## 🔬 Research Questions (RQs)

* **RQ1 (Detection Efficacy & Agreement):** How do **Checkov**, **Trivy**, and **KICS** compare in terms of Precision, Recall, F1-score, and inter-tool agreement when scanning labeled vulnerable Terraform modules?
* **RQ2 (Context Sensitivity — HCL vs. Plan):** To what extent does evaluating resolved Terraform execution plans (`tfplan.json`) improve detection recall over scanning raw `.tf` source files containing variable interpolations and nested modules?
* **RQ3 (Automated Remediation & Drift Recovery):** What is the syntactic and semantic pass rate (`terraform validate` + re-scan compliance) of deterministic rule-based patching when remediating static violations and simulated state drift?

---

## 🏗️ System Architecture

```text
┌─────────────────────────┐     ┌─────────────────────────────┐     ┌──────────────────────────┐
│  1. Benchmark Corpus    │────▶│  2. Multi-Scanner Harness   │────▶│  3. Metrics & Drift Lab  │
│  • 20 Terraform Modules │     │  • Checkov                  │     │  • Precision / Recall    │
│  • 40 Injected Flaws    │     │  • Trivy (config)           │     │  • HCL vs. Plan Delta    │
│  • ground_truth.json    │     │  • KICS                     │     │  • Auto-Patch & MTTR     │
└─────────────────────────┘     └─────────────────────────────┘     └──────────────────────────┘
```

### Repository Structure

```text
iac-security-drift-benchmark/
├── corpus/
│   ├── azure/                  # 10 Azure Terraform modules (VNet, NSG, Storage, VMSS)
│   ├── aws_docker/             # 10 AWS/Container Terraform modules (S3, IAM, SG)
│   ├── compliant_baselines/    # Clean reference modules for False Positive (FP) testing
│   └── ground_truth.json       # Mapping of modules to injected CWE/CIS vulnerability IDs
├── harness/
│   ├── runner.py               # Automated runner for Checkov, Trivy, and KICS (HCL & tfplan)
│   ├── plan_generator.sh       # Generates resolved tfplan.json artifacts without cloud apply
│   └── evaluator.py            # Computes Precision, Recall, F1-score, and scan latency
├── remediation/
│   ├── patcher.py              # Deterministic HCL auto-remediation engine for top rule IDs
│   └── drift_simulator.py      # Simulates state drift and measures recovery convergence
├── results/
│   └── .gitkeep                # Exported CSV logs, SARIF reports, and evaluation plots
├── docs/
│   └── literature_review.md    # Summary of related IEEE/ACM papers on IaC security smells
└── README.md
```

---

## 📊 Evaluation Metrics

| Metric | Definition / Formula | Purpose |
| :--- | :--- | :--- |
| **Precision ($P$)** | $\frac{TP}{TP + FP}$ | Measures false-alarm noise on compliant baselines. |
| **Recall ($R$)** | $\frac{TP}{TP + FN}$ | Measures percentage of injected flaws successfully caught. |
| **F1-Score** | $2 \cdot \frac{P \cdot R}{P + R}$ | Harmonic mean representing overall scanner effectiveness. |
| **Scan Latency** | Mean wall-clock runtime (ms) across 5 trials | Quantifies CI/CD pipeline performance overhead. |
| **Plan Gain ($\Delta R$)** | $R_{\text{tfplan}} - R_{\text{HCL}}$ | Quantifies accuracy gains from variable/graph resolution. |
| **Patch Pass Rate** | $\frac{\text{Valid Remediated Modules}}{\text{Total Patched Modules}} \times 100$ | Verifies that auto-patches preserve valid Terraform syntax. |

---

## 🛠️ Tech Stack & Prerequisites

* **Infrastructure-as-Code:** Terraform (`>= 1.6`)
* **Static Scanners:** Checkov, Aqua Trivy, Checkmarx KICS (Docker/CLI)
* **Automation & Analysis:** Python 3.11+ (`pandas`, `matplotlib`, `python-hcl2`), Bash (WSL2 / Ubuntu)

---

## 📅 2-Week Implementation Roadmap

- [x] **Phase 1:** Define Research Questions, benchmark architecture, and initialize repository.
- [ ] **Phase 2:** Complete literature review of 5 core papers on IaC security smells and configuration drift.
- [ ] **Phase 3:** Build the 20-module Terraform benchmark corpus and `ground_truth.json`.
- [ ] **Phase 4:** Implement `runner.py` and execute comparative scans across raw HCL and `tfplan.json`.
- [ ] **Phase 5:** Implement auto-remediation & drift recovery tests, analyze results, and compile final IEEE report.
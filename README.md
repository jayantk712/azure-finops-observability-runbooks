# Azure FinOps, Automation & Observability Runbooks

[![PowerShell](https://img.shields.io/badge/PowerShell-7.4%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://learn.microsoft.com/powershell/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

Production-ready PowerShell and Python automation runbooks for **Azure FinOps**, cost optimization, governance policies, tagging enforcement, and observability.

## Automation Loop

```mermaid
flowchart LR
    RUN["PowerShell / Python Runbooks"] --> FIN["Cost & Budget Optimization"]
    RUN --> POL["Governance & Tagging Policies"]
    FIN --> OBS["Azure Monitor & Log Analytics"]
```

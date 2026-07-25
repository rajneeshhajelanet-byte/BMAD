# BMAD-METHOD Technical Architecture

## 📖 Introduction
BMAD-METHOD is an **Agile AI orchestration framework** designed to unify multi-agent workflows across the software development lifecycle (SDLC).  
It enables **scale-domain-adaptive workflows**, meaning processes adjust dynamically to project complexity and domain requirements.

---

## 🏗 System Architecture
BMAD-METHOD is structured into layered components:

- **Core Engine:** Node.js orchestrator with Python integration.  
- **Agent Layer:** Domain experts defined in `AGENTS.md` (PM, Architect, Developer, Tester, Security, UX).  
- **Workflow Layer:** 34+ lifecycle workflows covering planning → deployment.  
- **Extension Modules:** TEA (testing), BMGD (game dev), CIS (creative suite).  
- **Party Mode:** Multi-agent collaboration hub for distributed teams.

---

## ⚙️ Installation & Setup
- **Requirements:** Node.js v20.12+, Python 3.10+.  
- **Install:**  
  ```bash
  npx bmad-method install

<div align="left">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2800&pause=1000&color=38BDF8&vCenter=true&width=720&lines=Akashdeep+Chakraborty;B.Tech+CSE+%7C+Aspiring+Data+%26+Software+Engineer;Real-Time+Risk+%26+Data+Pipelines" alt="Typing SVG" />

# Akashdeep Chakraborty
**B.Tech CSE Undergraduate · Aspiring Data Engineer & Software Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akashdeep-chakraborty-cs)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Akashdeep-bit-gif)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:sailordeep123@gmail.com)

</div>

---

### About Me

- **Current Focus:** Building real-time financial risk engines, streaming pipelines, and backend systems using **Python**, **SQL**, **Node.js**, and **React**.
- **Education:** B.Tech in Computer Science & Engineering at **Techno India University, Kolkata** (2024 – 2029).
- **Target Roles:** **Data Engineer** and **Software Engineer** (ETL/ELT pipelines, relational databases, APIs, and event-driven systems).

---

### Core Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | `Python` `SQL` `C++` `C` `Java` `JavaScript (ES6+)` |
| **Backend & Realtime** | `Node.js` `Express.js` `REST APIs` `Socket.io` |
| **Data & Databases** | `PostgreSQL` `MySQL` `Data Ingestion Pipelines` `Time-Series & Risk Modeling` |
| **Frontend & Infra** | `React` `Vite` `Docker` `Linux CLI` `WSL` `Git & GitHub` |

---

### System Architecture Overview

```text
+-------------------------------------------------------------------+
|                 AEGIS RISK TERMINAL (React + Vite)                |
|   Live VaR / CVaR / Sharpe  |  Crash Simulator  |  HFT Guard   |
+---------------------------------+---------------------------------+
                                  ^ (Socket.io 2s Telemetry)
                                  |
+---------------------------------v---------------------------------+
|            NODE.JS / EXPRESS RISK & STREAMING ENGINE              |
|       95% Parametric VaR   |   CVaR   |   20% HFT Circuit Breaker   |
+---------------------------------+---------------------------------+
                                  ^                   ^
                +-----------------+                   +-----------------+
                |                                                       |
+---------------v---------------+                       +---------------v---------------+
|   MySQL (fintrack_db)         |                       |  PostgreSQL + Python / Docker |
|   Balances, Trades, Holdings  | <----- AURA / --------> |  ETL Pipelines & Time-Series  |
+-------------------------------+     TradeStream       +-------------------------------+
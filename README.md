# Harsh Kedia

Software Engineer at **Microsoft** (Azure Service Fabric Managed Clusters) · Previously **Apple** (Apple Maps Data Engineering) & **Intel** (Habana Labs) · IIIT Nagpur

I build distributed cloud backend systems, high-throughput data platforms, and deterministic risk/execution infrastructure in **C#, Java, Scala, Python, and C++**.

---

### Open-Source & Side Projects

| Project | Description | Live App |
|---|---|---|
| **[TradeGate](https://github.com/hkedia08/tradegate)** | Free in-browser order risk preflight for real broker holdings CSVs + 1-line universal MCP safety proxy for AI trading agents (6 broker profiles: Alpaca, Zerodha, IBKR, Hyperliquid, Coinbase, Generic) — `policy.yaml` presets, HITL soft-cap gate, latching kill switch & SHA-256 audit log (`pip install tradegate-firewall`). | [Live App](https://tradegate.whitebeach-f6053e4d.centralindia.azurecontainerapps.io) · [60s Demo](https://youtu.be/r3Z49_OV32M) |
| **[Trading Desk](https://github.com/hkedia08/trading-desk)** | Private in-browser portfolio analyzer for Zerodha & broker holdings CSVs (invested cost, snapshot value, unrealized P&L, concentration, TradeGate handoff) + NSE/U.S. Backtest Lab (2026 SEBI statutory costs, 500-path Monte Carlo, saved run comparison) & read-only paper desk. | [Live App](https://trading-desk.whitebeach-f6053e4d.centralindia.azurecontainerapps.io) · [60s Demo](https://youtu.be/EY2NbOZgz1c) |
| **[Ghostless](https://github.com/hkedia08/ghostless)** | Direct company ATS job search across 200+ boards (Greenhouse, Ashby, Lever, SmartRecruiters) — listing date & update signals, saved searches, browser-local resume matching, filtered RSS/CSV exports & MCP server (`pip install ghostless`). | [Live App](https://ghostless.whitebeach-f6053e4d.centralindia.azurecontainerapps.io) · [60s Demo](https://youtu.be/zPwfO8u2Uco) |
| **[Trading Research](https://github.com/hkedia08/trading-research)** | 330+ honest negative backtest studies (NSE & U.S. equities, statutory costs, Deflated Sharpe Ratio) and 4 SHA-256-frozen forward paper ledgers. | [Repository](https://github.com/hkedia08/trading-research) |

### Background
- **Microsoft** — Stateful resource provider backend for Azure Service Fabric Managed Clusters (zero-downtime AZ migrations across 6,000+ clusters / 250K+ nodes, VMSS provisioning, and automated canary rollout health across 700K+ nodes).
- **Apple (Apple Maps)** — High-throughput data pipelines processing 1M+ daily photos and 5TB+/day GPS telemetry across 50+ vendors; cut ETL latency by 90% and rolled out platform-wide mTLS authentication.
- **Intel (Habana Labs)** — Optimized deep learning kernels on Gaudi AI accelerators (up to 80x speedup) and built cross-framework ML operators for PyTorch, TensorFlow, and ONNX.
- **Published Research** — Co-authored [*Geometric Algorithm for Generalized Inverse of Rank Deficient Real Matrices*](https://link.springer.com/chapter/10.1007/978-981-97-2066-8_12) (*Springer LNNS Vol. 964, ICMC 2024, pp. 123–136*) at Intel — introduced **GenPinv**, an LU/QR four-fundamental-subspaces projection algorithm for computing Moore–Penrose pseudoinverses of large rank-deficient matrices without SVD, with a formal basis-invariance/uniqueness proof and double-precision max absolute error down to `6.07e-12` vs. MATLAB `pinv()` on `5512×5512` matrices.

### Links
- **Email:** [harshkedia600@gmail.com](mailto:harshkedia600@gmail.com)
- **LinkedIn:** [linkedin.com/in/hk-2608](https://www.linkedin.com/in/hk-2608/)
- **X (Twitter):** [@__harsh2608](https://x.com/__harsh2608)
- **PyPI:** [tradegate-firewall](https://pypi.org/project/tradegate-firewall/) · [ghostless](https://pypi.org/project/ghostless/)
# Harsh Kedia

Software Engineer at **Microsoft** (Azure Service Fabric Managed Clusters) · Previously **Apple** (Apple Maps Data Engineering) & **Intel** (Habana Labs) · IIIT Nagpur

I build distributed cloud backend systems, high-throughput data platforms, and deterministic risk/execution infrastructure in **C#, Java, Scala, Python, and C++**.

---

### Open-Source & Side Projects

| Project | Description | Live Demo |
|---|---|---|
| **[TradeGate](https://github.com/hkedia08/tradegate)** | 1-line universal MCP safety proxy & deterministic pre-trade execution firewall for AI trading agents (6 broker profiles: Alpaca, Zerodha, IBKR, Hyperliquid, Coinbase, Generic) — `policy.yaml` presets, HITL soft-cap gate, latching kill switch, SHA-256 audit log & Chaos Agent Arena (`pip install tradegate-firewall`). | [Live Demo (Azure)](https://tradegate.whitebeach-f6053e4d.centralindia.azurecontainerapps.io) · [60s Demo](https://youtu.be/r3Z49_OV32M) |
| **[Trading Desk](https://github.com/hkedia08/trading-desk)** | Paper-only systematic trading & risk workbench for NSE (India) & U.S. equities — interactive Backtest Lab, 2026 SEBI statutory costs, Monte Carlo stress testing, crash-safe OMS, kill switch & 1-click TradeGate policy export. | [Live Demo (Azure)](https://trading-desk.whitebeach-f6053e4d.centralindia.azurecontainerapps.io) · [60s Demo](https://youtu.be/EY2NbOZgz1c) |
| **[Ghostless](https://github.com/hkedia08/ghostless)** | Zero ghost jobs — live 201-board direct ATS job radar across Greenhouse, Ashby, Lever, SmartRecruiters & Workday with Ghost X-Ray `first_published` freshness filter, client-side resume matcher, RSS & MCP server (`pip install ghostless`). | [Live Demo (Azure)](https://ghostless.whitebeach-f6053e4d.centralindia.azurecontainerapps.io) · [60s Demo](https://youtu.be/zPwfO8u2Uco) |
| **[Trading Research](https://github.com/hkedia08/trading-research)** | 330+ honest negative backtest studies (NSE & U.S. equities, statutory costs, Deflated Sharpe Ratio) and 4 SHA-256-frozen forward paper ledgers. | [Repository](https://github.com/hkedia08/trading-research) |

### Background
- **Microsoft** — Stateful resource provider backend for Azure Service Fabric Managed Clusters (zero-downtime AZ migrations across 6,000+ clusters / 250K+ nodes, VMSS provisioning, and automated canary rollout health across 700K+ nodes).
- **Apple (Apple Maps)** — High-throughput data pipelines processing 1M+ daily photos and 5TB+/day GPS telemetry across 50+ vendors; cut ETL latency by 90% and rolled out platform-wide mTLS authentication.
- **Intel (Habana Labs)** — Optimized deep learning kernels on Gaudi AI accelerators (up to 80x speedup) and built cross-framework ML operators for PyTorch, TensorFlow, and ONNX.
- **Published Research** — Co-authored [*Geometric Algorithm for Generalized Inverse of Rank Deficient Real Matrices*](https://link.springer.com/chapter/10.1007/978-981-97-2066-8_12) (*Springer LNNS Vol. 964, ICMC 2024, pp. 123–136*) at Intel — introduced **GenPinv**, an LU/QR four-fundamental-subspaces projection algorithm for computing Moore–Penrose pseudoinverses of large rank-deficient matrices without SVD, with a formal basis-invariance/uniqueness proof and double-precision max absolute error down to `6.07e-12` vs. MATLAB `pinv()` on `5512×5512` matrices.

### Links
- **Email:** [harshkedia600@gmail.com](mailto:harshkedia600@gmail.com)
- **LinkedIn:** [linkedin.com/in/hk-2608](https://www.linkedin.com/in/hk-2608/)
- **X (Twitter):** [@__harsh2608](https://x.com/__harsh2608)
- **PyPI:** [tradegate-firewall](https://pypi.org/project/tradegate-firewall/) · [ghostless](https://pypi.org/project/ghostless/)

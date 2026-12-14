# Risk-Aware Adaptive Traffic Signal Control

Research repository supporting the master's thesis **Design and Simulation-Based Evaluation of a Risk-Aware Digital Twin Framework for Adaptive Traffic Signal Control**.

- **Author:** Pham Quang Nhan
- **Supervisor:** Assoc. Prof. Dr. Tran Minh Quang
- **Institution:** Ho Chi Minh City University of Technology (HCMUT), Vietnam National University Ho Chi Minh City (VNU-HCM)
- **Year:** 2026

## 1. Research Overview

The proposed framework connects graph-based traffic representation, operational-risk assessment and feasible adaptive signal timing decisions within a Digital Twin architecture.

Six complementary operational-risk indicators are considered: congestion, instability, spillback, delay, demand imbalance and network stress. The proposed risk-aware rule-based policy uses these indicators to inform service priorities, protective restrictions and bounded green-time redistribution, rather than minimizing a weighted aggregate risk score.

## 2. Experimental Design

### Traffic Networks

| Network | Signalized junctions | Completed runs |
|---|---:|---:|
| An Duong Vuong (ADV) | 6 | 80 |
| Plymouth Road | 11 | 80 |
| Cologne8 | 8 | 80 |
| Ingolstadt7 | 7 | 80 |
| **Total** | **32** | **320** |

### Dataset Sources and Simulation Inputs

The four simulation archives already include the network topology, vehicle demand and scenario configurations used by their respective implementations. No separate dataset download is required to run the packaged scenarios.

| Network | Dataset source / provenance | Input location within simulation archive | Dataset license / attribution |
|---|---|---|---|
| ADV | Locally prepared An Duong Vuong SUMO network and scenario demand | `network/map.net.xml`, `routes.rou.xml`, `demand/`, `config/` | Original third-party map provenance and redistribution terms should be confirmed; no dataset license is identified in the supplied archive. |
| Plymouth | [Daniel Avila — SUMO Traffic Signal Control Simulation](https://github.com/daavila1/sumo-traffic-signal-control-simulation), Plymouth Road, Ann Arbor | `dataset/` (`plymouth.net.xml`, `plymouth.rou.xml`, `plymouth.sumocfg`, detector and scenario files) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as declared by the upstream project; see `dataset/ATTRIBUTION.md`. |
| Cologne8 | [RESCO benchmark](https://github.com/Pi-Star-Lab/RESCO), based on the [TAPAS Cologne scenario](https://sumo.dlr.de/docs/Data/Scenarios/TAPASCologne.html) | `data/cologne8/` (`cologne8.net.xml`, `cologne8.rou.xml`, `cologne8.sumocfg`, scenario files) | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/), as stated in the bundled `data/cologne8/LICENSE`. |
| Ingolstadt7 | [RESCO benchmark](https://github.com/Pi-Star-Lab/RESCO), based on [InTAS — Ingolstadt Traffic Scenario](https://github.com/silaslobo/InTAS) | `data/` (`ingolstadt7.net.xml`, `ingolstadt7.rou.xml`, `ingolstadt7.sumocfg`, scenario files) | GNU GPL v3 license text retained in `data/LICENSE`; consult upstream notices for applicable terms. |

The RESCO references identify the benchmark family (Ault and Sharon, *Reinforcement Learning Benchmarks for Traffic Signal Control*, NeurIPS 2021 Datasets and Benchmarks Track), not a verified exact upstream commit of the local files. The packaged inputs include study-specific scenario configurations and, where applicable, modified demand. Consult the archive-specific documentation for the distinction between native and derived inputs. These are simulation inputs, not a release of raw field observations.

Preserve upstream attribution and license notices, including applicable OpenStreetMap attribution and data terms where relevant. The source links are provided for provenance; dataset-specific licenses are not replaced by a single repository-wide license.

### Comparative Control Strategies

| ID | Control strategy | CLI identifier |
|---|---|---|
| FT | Fixed-Time Control | `fixed_time` |
| QB | Queue-Based Control | `queue_based` |
| MP | Max-Pressure Control | `max_pressure` |
| MPC | Model Predictive Control | `mpc` |
| RA-RB | Risk-Aware Rule-Based Control | `risk_aware_rule_based` |

### Traffic Scenarios

| ID | Scenario | CLI identifier |
|---|---|---|
| S1 | Ideal traffic | `ideal_traffic` |
| S2 | Peak-hour congestion | `peak_hour_congestion` |
| S3 | Incident capacity reduction | `incident_capacity_reduction` |
| S4 | Demand imbalance / flow fluctuation | `demand_imbalance_flow_fluctuation` |

### Experimental Configuration

| Parameter | Value |
|---|---|
| Simulation platform | SUMO |
| Control interface | TraCI |
| Simulation duration | 3,600 s |
| Simulation step | 0.1 s |
| Random seeds | 42, 43, 44, 45 |
| Total completed runs | 4 networks × 4 scenarios × 5 controllers × 4 seeds = 320 |

## 3. Repository Contents

Each network has a standalone simulation implementation archive and a corresponding aggregated experimental results archive.

| Network | Simulation implementation | Aggregated results |
|---|---|---|
| ADV | [ADV_Report_Aligned_V5_MPC.zip](ADV_Report_Aligned_V5_MPC.zip) | [01_ADV_aggregated.zip](01_ADV_aggregated.zip) |
| Plymouth | [Plymouth_Report_Aligned_V5_MPC.zip](Plymouth_Report_Aligned_V5_MPC.zip) | [02_Plymouth_aggregated.zip](02_Plymouth_aggregated.zip) |
| Cologne8 | [Cologne8_Report_Aligned_V5_MPC.zip](Cologne8_Report_Aligned_V5_MPC.zip) | [03_Cologne8_aggregated.zip](03_Cologne8_aggregated.zip) |
| Ingolstadt7 | [Ingolstadt7_Report_Aligned_V5_MPC.zip](Ingolstadt7_Report_Aligned_V5_MPC.zip) | [04_Ingolstadt7_aggregated.zip](04_Ingolstadt7_aggregated.zip) |

The `V5_MPC` suffix identifies the packaged implementation revision; each simulation archive supports all five controllers, not MPC alone.

Each aggregated archive contains:

| File | Description |
|---|---|
| `all_runs.csv` | Run-level network performance metrics and diagnostics (80 rows per network). |
| `execution_status.csv` | Execution status records. |
| `intersection_throughput.csv` | Intersection-level throughput records. |
| `intersection_throughput_summary.csv` | Aggregated intersection throughput. |
| `moe_summary.csv` | Aggregated measures of effectiveness. |

Extract the four results archives into separate directories to avoid overwriting their identically named `aggregated/` folders.

## 4. Running the Simulations

### Prerequisites

- Python 3.10 or later.
- Eclipse SUMO installed and available on `PATH`, or configured through `SUMO_BINARY`.
- Python dependencies listed in the selected implementation archive.

Download and extract the desired simulation archive, then open a terminal in its extracted project root (the directory containing `main.py`). Follow its internal `README.md` for network-specific setup, scenario definitions and implementation details.

```bash
python -m pip install -r requirements.txt -r requirements-dev.txt
sumo --version
```

Run a short smoke test before a full experiment:

```bash
python main.py --scenario ideal_traffic --controller fixed_time --seed 42 --duration 180 --experiment-id smoke_01
```

Inspect the planned experiment matrix without starting SUMO:

```bash
python experiments/run_report_suite.py --experiment-id reproduction_01 --dry-run
```

Execute the default 80-run suite for the selected network, then aggregate its outputs:

```bash
python experiments/run_report_suite.py --experiment-id reproduction_01 --workers 4
python experiments/run_report_suite.py --experiment-id reproduction_01 --aggregate-only
```

Adjust the worker count to available computing resources. Use a new experiment identifier when changing settings. The commands describe how to run the supplied implementation; exact reproduction of the reported runs requires the corresponding original environment, configuration and implementation verification.

## 5. Evaluation and Interpretation

The traffic operational evaluation reports six measure-of-effectiveness families: throughput (intersection and network), average queue length, average real delay, average waiting time, average travel time and average number of stops.

The completed runs provide descriptive comparative evidence. Differences in controller action spaces, network-specific implementations, measurement assumptions and calibration requirements should be considered when interpreting the results. The supplied source archives and aggregate records alone do not independently establish exact per-run implementation equivalence or activation of every risk-specific rule. Regional control requires a calibrated network-stress reference; it is disabled in the supplied default configurations.

This repository supports the simulation-based evaluation. Digital Twin demonstration design, synchronization metrics and field-deployment considerations are treated separately in the thesis. The supplied aggregate results are not measurements of Digital Twin synchronization quality.

## 6. Attribution

Network-specific source attribution and applicable third-party notices are retained within the supplied archives where provided. Refer to the original dataset documentation and applicable licensing terms before redistributing or reusing network data and code.

When referencing this research, cite the thesis title, author, institution and year listed above.

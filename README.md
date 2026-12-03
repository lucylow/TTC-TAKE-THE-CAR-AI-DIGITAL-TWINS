# TTC-AI-DIGITAL-TWINS
TTC. TAKE THE CAR. AI Project Digital Twins. 

![](https://github.com/lucylow/TTC-TAKE-THE-CAR-AI-DIGITAL-TWINS/blob/main/Neon%20TransitTwin%20Urban%20Network.png?raw=true)

# TRANSITTWIN
## The Intelligence Layer for Urban Mobility

**Simulate. Learn. Coordinate. Improve.**

TransitTwin is a research-oriented urban mobility digital twin designed to explore how artificial intelligence, multi-agent reinforcement learning, graph-based forecasting, and microscopic simulation can improve public-transit coordination.

The project begins with a bounded Toronto transit corridor and builds toward a modular research environment in which transit operations can be represented, simulated, measured, and evaluated under normal and disrupted conditions.

The goal is not to connect an experimental AI model to real transit vehicles. TransitTwin is designed as a **simulation-first, read-only research platform**. Its purpose is to investigate possible operational strategies safely, compare them with baselines, and make the results understandable through visual analytics.

> **Research and safety notice:** TransitTwin is not an official TTC system. It does not control vehicles, change signals, dispatch real operators, or access private passenger payment records. Live data integrations, where implemented, should be read-only. Simulated, synthetic, historical, and live data must remain clearly distinguishable.

---

# PAGE 01 — PROJECT OVERVIEW

## 1.1 What is TransitTwin?

Urban transit systems are complex networks. A delay on one route can influence passenger waiting times, vehicle spacing, transfer opportunities, congestion, and downstream service reliability.

TransitTwin represents these interacting processes through a digital twin: a computational model of a defined transit network that can be used to simulate operating conditions and test alternative decisions.

The platform combines:

- A visual transit operations command centre.
- A route and stop network representation.
- A scenario engine for operational disruptions.
- A synthetic demand and telemetry environment.
- GTFS-oriented data ingestion and normalization.
- Statistical demand forecasting.
- A multi-agent reinforcement-learning research environment.
- An experiment registry and evaluation framework.
- Analytics for headways, waiting time, reliability, and service quality.

The first research scope is intentionally bounded around Toronto's **504 King streetcar corridor**, with relevant transfer effects and surrounding network relationships represented where useful.

This bounded approach makes the system easier to inspect, calibrate, and evaluate than attempting to simulate every Toronto transit route from the beginning.

## 1.2 Core research question

> Can a simulation-based, multi-agent decision system improve transit-service coordination under uncertain demand and operational disruptions, compared with transparent baseline strategies?

This question can be broken into five research problems:

1. How should a transit corridor be represented as a computational network?
2. How can passenger demand and travel conditions be estimated from available data?
3. How should disruption scenarios be represented consistently?
4. Can multiple agents learn useful coordination strategies?
5. How can improvements be measured without hiding trade-offs or relying on misleading metrics?

## 1.3 Product principles

| Principle | Implementation |
|---|---|
| Simulation first | AI decisions are tested in a simulated environment |
| Data provenance | Every dataset has a source and data-quality status |
| Explainability | Recommendations expose their inputs and rationale |
| Reproducibility | Experiments record parameters, seeds, and metrics |
| Modular architecture | Forecasting, simulation, and optimization are separate |
| Safe boundaries | No direct vehicle-control functionality |
| Honest AI status | A training scaffold is not described as a trained model |
| Visual clarity | Operational state is presented through maps and analytics |

## 1.4 Target users

**Transit researchers:** Investigate network dynamics and service coordination.

**Machine-learning engineers:** Develop graph-based forecasting and reinforcement-learning systems.

**Transportation planners:** Explore hypothetical scenarios and service-level trade-offs.

**Students and educators:** Learn how network science, simulation, and reinforcement learning apply to urban transportation.

**Software engineers:** Extend the project with data adapters, model services, and visualization modules.

## 1.5 Current capabilities and research status

| Component | Project status |
|---|---|
| React + TypeScript interface | Starter application |
| Operations command centre | Demo-oriented interface |
| Scenario Studio | Synthetic scenario workflow |
| Demo simulation API | FastAPI foundation |
| Heuristic dispatch policy | Baseline/demo policy |
| GTFS ingestion | Research expansion foundation |
| Graph construction | Research expansion foundation |
| Feature engineering | Research expansion foundation |
| Statistical forecasting | Prototype research capability |
| Multi-agent environment | Training scaffold |
| MAPPO | Training scaffold; not a validated trained policy |
| ST-GNN | Architecture/research direction; trained checkpoint required |
| SUMO integration | Planned/optional simulation integration; network calibration outstanding |
| Live TTC integration | Not claimed as a validated production integration |
| Experiment registry | Research foundation |
| Real passenger counts | Not assumed from vehicle location data |

The application should never display an untrained model as though it has already learned an effective transit strategy.

---

# PAGE 02 — SYSTEM ARCHITECTURE

## 2.1 High-level architecture

TransitTwin is organized into five logical layers:

1. **Presentation layer:** User-facing interface and visualizations.
2. **Application layer:** API endpoints, orchestration, scenario management, and simulation control.
3. **Research layer:** Forecasting, reinforcement learning, evaluation, and experiment management.
4. **Data layer:** GTFS, telemetry, network graphs, synthetic data, and experiment records.
5. **Simulation layer:** Corridor dynamics, vehicle movement, demand, disruptions, and optional SUMO integration.

```mermaid
flowchart TB
    U[Researcher / User]

    subgraph UI["Presentation Layer"]
        CMD[Operations Command Centre]
        MAP[Transit Network View]
        SCN[Scenario Studio]
        LAB[AI Decision Lab]
        ANA[Analytics Dashboard]
        OBS[Data Observatory]
    end

    subgraph APP["Application Layer"]
        API[FastAPI Service]
        ORCH[Simulation Orchestrator]
        STATE[State Manager]
        AUTH[Configuration and Validation]
    end

    subgraph ML["Research and Intelligence Layer"]
        DEMAND[Demand Forecasting]
        GRAPH[Graph Feature Pipeline]
        MARL[Multi-Agent RL]
        POLICY[Baseline Policies]
        EVAL[Evaluation Engine]
    end

    subgraph DATA["Data Layer"]
        GTFS[GTFS Static]
        RT[GTFS-Realtime Adapter]
        SYN[Synthetic Data]
        DB[(SQLite Experiment Registry)]
        CACHE[Normalized Telemetry]
    end

    subgraph SIM["Simulation Layer"]
        ENV[Transit Environment]
        VEH[Vehicle State]
        PASS[Passenger Demand]
        DISR[Disruption Engine]
        SUMO[Optional SUMO / TraCI]
    end

    U --> UI
    UI --> API
    API --> ORCH
    API --> STATE
    API --> AUTH
    ORCH --> ENV
    ORCH --> DEMAND
    ORCH --> MARL
    ORCH --> POLICY
    DEMAND --> GRAPH
    GTFS --> GRAPH
    RT --> CACHE
    SYN --> ENV
    GRAPH --> ENV
    ENV --> EVAL
    MARL --> EVAL
    POLICY --> EVAL
    EVAL --> DB
    SUMO -. optional adapter .-> ENV
    DB --> ANA
    CACHE --> OBS
    STATE --> MAP
```

## 2.2 Architectural boundaries

The user interface must not contain simulation rules or machine-learning training logic.

The API layer is responsible for validating requests and coordinating backend operations.

The simulation environment is responsible for maintaining the simulated world.

The forecasting system estimates future conditions. It does not independently decide which operational action should be taken.

The decision system selects actions based on the observation it receives. It should not bypass environment validation.

The evaluation system measures outcomes independently of the algorithm being evaluated.

## 2.3 Why these boundaries matter

A monolithic implementation makes it difficult to determine whether an apparent improvement comes from better forecasting, a changed simulation rule, or a different decision policy.

Separate components allow experiments to isolate these effects.

For example, a researcher should be able to compare:

- The same simulation using a fixed-headway baseline.
- The same simulation using a heuristic dispatch policy.
- The same simulation using a trained MARL policy.
- The same policy with and without a demand forecast.

This creates a more defensible comparison than changing several system components simultaneously.

---

# PAGE 03 — REPOSITORY STRUCTURE

## 3.1 Suggested repository organization

The following structure describes the intended modular organization. Individual filenames may differ between starter and expansion versions.

```text
TransitTwin/
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── .gitignore
├── .env.example
│
├── frontend/
│   ├── package.json
│   ├── index.html
│   ├── vite.config.ts
│   ├── tsconfig.json
│   │
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── components/
│       │   ├── CommandCentre/
│       │   ├── TransitMap/
│       │   ├── ScenarioStudio/
│       │   ├── DecisionLab/
│       │   ├── Analytics/
│       │   └── DataObservatory/
│       │
│       ├── pages/
│       ├── hooks/
│       ├── services/
│       ├── types/
│       ├── data/
│       └── styles/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   ├── simulation/
│   │   ├── policies/
│   │   ├── scenarios/
│   │   └── schemas/
│   │
│   ├── tests/
│   └── requirements.txt
│
├── research/
│   ├── data/
│   │   ├── ingestion/
│   │   ├── normalization/
│   │   ├── validation/
│   │   └── provenance/
│   │
│   ├── graph/
│   │   ├── construction/
│   │   ├── features/
│   │   └── topology/
│   │
│   ├── forecasting/
│   │   ├── statistical/
│   │   ├── stgnn/
│   │   └── evaluation/
│   │
│   ├── marl/
│   │   ├── environment/
│   │   ├── agents/
│   │   ├── policies/
│   │   ├── training/
│   │   └── evaluation/
│   │
│   ├── sumo/
│   │   ├── network/
│   │   ├── routes/
│   │   ├── scenarios/
│   │   └── adapters/
│   │
│   └── experiments/
│       ├── configurations/
│       ├── results/
│       └── reports/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── research/
│   ├── data-dictionary/
│   └── diagrams/
│
└── scripts/
    ├── setup/
    ├── data/
    ├── evaluation/
    └── development/
```

## 3.2 Module responsibilities

| Module | Responsibility |
|---|---|
| `frontend/` | Interface, state visualization, charts, user interaction |
| `backend/app/api/` | HTTP and WebSocket interfaces |
| `backend/app/simulation/` | Simulation state and time progression |
| `backend/app/policies/` | Baseline and heuristic decisions |
| `research/data/` | Data loading, normalization, validation |
| `research/graph/` | Transit graph construction and features |
| `research/forecasting/` | Demand and travel-time estimation |
| `research/marl/` | Multi-agent environment, training, evaluation |
| `research/sumo/` | Microscopic simulation adapters |
| `research/experiments/` | Experiment configuration and results |
| `docs/` | Technical and research documentation |

## 3.3 Design requirement

Each major module should expose a small, documented interface.

For example, a forecasting module should accept validated input features and return predictions with metadata. It should not directly modify vehicle state.

A policy module should accept an observation and return a candidate action. The environment should still validate that action before applying it.

---

# PAGE 04 — THE TORONTO CORRIDOR DIGITAL TWIN

## 4.1 Initial scope: 504 King

TransitTwin uses a bounded corridor as its starting point.

The 504 King corridor provides a meaningful research context because transit service is affected by:

- Stop spacing.
- Vehicle headways.
- Dwell times.
- Road congestion.
- Intersections.
- Passenger demand variation.
- Service disruptions.
- Transfers to other transit routes.

The model should represent only the level of network detail that the data and simulation can support.

It is better to have a smaller, testable digital twin than a visually impressive map whose underlying movement rules are not calibrated.

## 4.2 Corridor representation

At a minimum, the corridor can be represented as an ordered sequence of stops and track segments.

Each stop should have a stable identifier, coordinates, route relationships, and relevant transfer information.

Each segment should have attributes such as:

- Length.
- Estimated travel time.
- Direction.
- Speed assumptions.
- Congestion or delay conditions.
- Historical or synthetic travel-time variation.

```mermaid
flowchart LR
    S1["Stop A"] --> E1["Segment 1"]
    E1 --> S2["Stop B"]
    S2 --> E2["Segment 2"]
    E2 --> S3["Stop C"]
    S3 --> E3["Segment 3"]
    E3 --> S4["Stop D"]

    S2 -. transfer relationship .-> T["Connected Transit Route"]
    S3 -. transfer relationship .-> X["Interchange / Network Node"]
```

This diagram is schematic. It is not an official map of TTC stop locations or service patterns.

## 4.3 Network entities

| Entity | Example fields |
|---|---|
| Route | `route_id`, `route_name`, `mode` |
| Stop | `stop_id`, `name`, `latitude`, `longitude` |
| Segment | `from_stop`, `to_stop`, `distance_m` |
| Vehicle | `vehicle_id`, `route_id`, `position`, `status` |
| Trip | `trip_id`, `route_id`, `direction_id` |
| Headway | `route_id`, `timestamp`, `minutes` |
| Transfer | `from_stop`, `to_stop`, `transfer_type` |
| Disruption | `type`, `location`, `start_time`, `duration` |

## 4.4 Network graph

Represent the transit system as a graph:

\[
G=(V,E)
\]

Where:

- \(V\) is the set of stops or network nodes.
- \(E\) is the set of route segments or connections.

A node can contain time-dependent features:

\[
x_i(t)=
[
d_i(t),h_i(t),q_i(t),c_i(t),w_i(t)
]
\]

Where:

- \(d_i(t)\): estimated passenger demand.
- \(h_i(t)\): headway-related feature.
- \(q_i(t)\): queue or waiting-passenger estimate.
- \(c_i(t)\): congestion or delay feature.
- \(w_i(t)\): weather or contextual feature.

These values may be measured, inferred, or synthetic. Their provenance must be retained.

---

# PAGE 05 — DATA SOURCES AND PROVENANCE

## 5.1 Data strategy

The project should support multiple data sources without treating them as interchangeable.

The principal categories are:

**GTFS Static:** Scheduled routes, trips, stop times, stops, and service calendars.

**GTFS-Realtime:** Where available, trip updates, vehicle positions, and service alerts.

**Synthetic data:** Artificially generated vehicle states, passenger demand, dwell times, disruptions, and travel-time variation.

**Historical observations:** Archived data used for retrospective analysis, where licensing and availability permit.

**External context:** Weather or other contextual variables, when properly sourced and timestamped.

## 5.2 Data provenance model

Every imported dataset should record:

| Field | Description |
|---|---|
| `dataset_id` | Unique dataset identifier |
| `source_name` | Publisher or source |
| `source_url` | Original location, if applicable |
| `dataset_type` | Static, realtime, historical, synthetic |
| `retrieved_at` | Retrieval timestamp |
| `service_date` | Date represented by the data |
| `license` | Known usage restrictions |
| `schema_version` | Parser or schema version |
| `validation_status` | Validation outcome |
| `is_synthetic` | Whether the data is synthetic |

## 5.3 Data lineage

```mermaid
flowchart TD
    A[GTFS Static] --> C[Raw Data Store]
    B[GTFS-Realtime] --> C
    S[Synthetic Generator] --> C
    H[Historical Data] --> C

    C --> V[Schema Validation]
    V --> N[Normalization]
    N --> F[Feature Engineering]
    F --> G[Transit Graph]
    F --> D[Forecasting Dataset]
    G --> M[Simulation Environment]
    D --> M

    M --> R[Experiment Results]
    R --> P[Reports and Analytics]
```

## 5.4 Synthetic data policy

Synthetic data is useful when real observations are incomplete or unavailable.

However, synthetic passenger arrivals must not be presented as real TTC passenger counts.

A generated dwell-time value must not be represented as a measured passenger boarding count.

A simulated travel-time distribution must not be described as a calibrated real-world traffic model unless calibration has been performed and documented.

The interface should visibly label data such as:

- `SYNTHETIC DEMO DATA`
- `HISTORICAL OBSERVATION`
- `LIVE READ-ONLY FEED`
- `MODEL ESTIMATE`
- `SIMULATION OUTPUT`

## 5.5 Passenger-count limitations

Vehicle positions and scheduled service data do not automatically reveal actual passenger occupancy.

Dwell time can be used as a noisy proxy or model feature, but it is influenced by multiple factors, including accessibility requirements, boarding processes, stop conditions, and operating procedures.

Therefore:

\[
\text{Dwell Time} \neq \text{Passenger Count}
\]

A model trained on synthetic demand should be evaluated as a synthetic-demand model until suitable observational validation data becomes available.

---

# PAGE 06 — GTFS INGESTION AND NORMALIZATION

## 6.1 Purpose

The GTFS pipeline converts transit schedule information into structured records suitable for graph construction and simulation.

The expected static GTFS files include:

- `agency.txt`
- `routes.txt`
- `trips.txt`
- `stops.txt`
- `stop_times.txt`
- `calendar.txt`
- `calendar_dates.txt`

Additional files may be supported when present.

## 6.2 Ingestion pipeline

```mermaid
flowchart TD
    A[GTFS Archive or Directory] --> B[File Discovery]
    B --> C[Required File Validation]
    C --> D[CSV Parsing]
    D --> E[Identifier Validation]
    E --> F[Referential Integrity Checks]
    F --> G[Time Normalization]
    G --> H[Route and Stop Relationships]
    H --> I[Normalized Dataset]
    I --> J[Graph Builder]
    I --> K[Simulation Schedule Adapter]
    I --> L[Data Quality Report]
```

## 6.3 Validation checks

The ingestion process should test:

1. Required files exist.
2. Required columns are present.
3. Stop identifiers referenced by stop times exist.
4. Trip identifiers referenced by stop times exist.
5. Route identifiers referenced by trips exist.
6. Stop sequences are internally consistent.
7. Timestamps can be parsed.
8. Service calendars are interpretable.
9. Duplicate identifiers are detected.
10. Missing coordinates are reported.

Invalid records should be reported rather than silently discarded.

## 6.4 GTFS time handling

GTFS service times can extend beyond midnight. Time normalization must preserve the service-day interpretation rather than assuming every time is a clock value from `00:00` to `23:59`.

The system should keep original values and normalized values when transformations are applied.

## 6.5 Realtime normalization

Realtime messages can be inconsistent, incomplete, late, or unavailable.

A normalized telemetry record should include:

```json
{
  "source": "gtfs_realtime",
  "vehicle_id": "vehicle_demo_001",
  "route_id": "504",
  "timestamp": "2026-12-02T12:00:00Z",
  "latitude": 43.0,
  "longitude": -79.0,
  "status": "observed",
  "is_synthetic": false,
  "quality_flags": []
}
```

The coordinates above are illustrative placeholders, not a claimed live vehicle position.

## 6.6 Quality flags

Examples:

- `MISSING_TIMESTAMP`
- `STALE_OBSERVATION`
- `UNKNOWN_ROUTE`
- `UNKNOWN_STOP`
- `INVALID_COORDINATE`
- `DUPLICATE_RECORD`
- `OUT_OF_ORDER_UPDATE`
- `SYNTHETIC_SOURCE`

A data-quality report should retain counts and examples for each issue.

---

# PAGE 07 — DEMAND FORECASTING AND GRAPH FEATURES

## 7.1 Forecasting objective

The forecasting subsystem estimates future transit conditions over a defined time horizon.

Potential prediction targets include:

- Relative demand by stop.
- Passenger-arrival intensity.
- Segment travel time.
- Expected dwell time.
- Short-term headway deviation.
- Disruption-related delay estimates.

The model should identify which target it predicts. A demand forecast is not automatically a passenger-occupancy estimate.

## 7.2 Feature pipeline

Potential input features:

| Feature family | Examples |
|---|---|
| Temporal | Hour, weekday, service period |
| Network | Stop degree, segment length, route connectivity |
| Operational | Headway, delay, dwell-time proxy |
| Demand | Synthetic or observed arrival intensity |
| Contextual | Weather, event indicator |
| Disruption | Incident type, affected segment, duration |
| Historical | Lagged travel times, previous demand estimates |

## 7.3 Statistical baseline

A statistical baseline should be implemented before introducing a complex neural model.

For example, a seasonal moving average:

\[
\hat{y}_{t+1} =
\frac{1}{k}
\sum_{j=0}^{k-1} y_{t-j}
\]

This baseline is easy to interpret and provides a reference for assessing whether a more complex model adds value.

Other baseline approaches may include:

- Seasonal naive forecasting.
- Exponential smoothing.
- Linear regression.
- Gradient-boosted trees.
- Historical time-of-week averages.

## 7.4 Spatiotemporal graph neural network

A future ST-GNN can model relationships between connected transit stops and changes over time.

Let:

\[
X \in \mathbb{R}^{T \times N \times F}
\]

Where:

- \(T\): time steps.
- \(N\): graph nodes.
- \(F\): features per node.

The adjacency matrix:

\[
A \in \mathbb{R}^{N \times N}
\]

represents relationships between nodes.

A simplified spatial graph aggregation is:

\[
H^{(l+1)} =
\sigma(\tilde{A}H^{(l)}W^{(l)})
\]

Where:

- \(\tilde{A}\): normalized adjacency matrix.
- \(H^{(l)}\): node representations.
- \(W^{(l)}\): trainable weights.
- \(\sigma\): activation function.

A temporal component can process the sequence of node features using temporal convolutions, recurrent layers, or attention.

```mermaid
flowchart LR
    A[Historical Node Features] --> B[Feature Encoder]
    G[Transit Adjacency Matrix] --> C[Graph Aggregation]
    B --> C
    C --> D[Spatial Representation]
    D --> E[Temporal Model]
    E --> F[Forecast Head]
    F --> O[Demand / Travel-Time Estimates]
    O --> V[Uncertainty and Quality Metadata]
```

## 7.5 Forecast evaluation

For predictions \(\hat y_i\) and observed targets \(y_i\):

Mean Absolute Error:

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
\]

Root Mean Squared Error:

\[
RMSE =
\sqrt{
\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
}
\]

Mean Absolute Percentage Error should be used cautiously when actual values can be zero or close to zero.

Evaluation must use time-aware data splits to avoid training on information that would not have been available at prediction time.

## 7.6 Current research status

The statistical forecasting foundation is separate from a fully trained ST-GNN.

A trained ST-GNN requires:

- A defined prediction target.
- A validated dataset.
- Time-aware training, validation, and test splits.
- A documented feature schema.
- Training configuration.
- Saved model checkpoint.
- Baseline comparison.
- Evaluation report.

Until these exist, the interface should describe ST-GNN functionality as a research component or scaffold.

---

# PAGE 08 — MULTI-AGENT REINFORCEMENT LEARNING

## 8.1 Why multi-agent learning?

Transit systems involve multiple vehicles whose decisions interact.

A decision affecting one vehicle may influence:

- Its following vehicle.
- Headway balance.
- Passenger waiting times.
- Downstream stop crowding.
- Transfer connections.
- Service regularity.

This makes multi-agent reinforcement learning an interesting research direction.

TransitTwin explores a centralized-training, decentralized-execution approach.

## 8.2 Agent definition

An agent can represent a simulated vehicle or a defined operational decision unit.

Each agent receives an observation about its current operating context.

A simplified observation can contain:

\[
o_i(t)=
[
p_i(t),
h_i(t),
d_i(t),
q_i(t),
r_i(t)
]
\]

Where:

- \(p_i(t)\): vehicle position.
- \(h_i(t)\): local headway information.
- \(d_i(t)\): demand estimate.
- \(q_i(t)\): downstream queue estimate.
- \(r_i(t)\): disruption or route-state information.

## 8.3 Centralized training, decentralized execution

```mermaid
flowchart TB
    subgraph TRAIN["Centralized Training"]
        E[Shared Simulation Environment]
        O[Combined Agent Observations]
        C[Centralized Critic]
        P[Policy Parameters]
        E --> O
        O --> C
        C --> P
    end

    subgraph EXEC["Decentralized Execution"]
        A1[Agent 1 Policy]
        A2[Agent 2 Policy]
        A3[Agent 3 Policy]
        S[Local Observations]
        S --> A1
        S --> A2
        S --> A3
        A1 --> ACT[Candidate Actions]
        A2 --> ACT
        A3 --> ACT
    end

    P -. shared learned parameters .-> A1
    P -. shared learned parameters .-> A2
    P -. shared learned parameters .-> A3
    ACT --> VAL[Environment Action Validation]
    VAL --> E
```

The centralized critic can access global training information, while agents use local observations during execution.

## 8.4 MAPPO

Multi-Agent Proximal Policy Optimization extends PPO-style policy optimization to multi-agent environments.

The clipped policy objective can be written as:

\[
L^{CLIP}(\theta)=
\mathbb{E}_t
\left[
\min
\left(
r_t(\theta)\hat A_t,
\operatorname{clip}(r_t(\theta),1-\epsilon,1+\epsilon)\hat A_t
\right)
\right]
\]

Where:

\[
r_t(\theta)=
\frac{\pi_\theta(a_t|o_t)}
{\pi_{\theta_{old}}(a_t|o_t)}
\]

and \(\hat A_t\) is the estimated advantage.

The value function provides a baseline for estimating expected returns.

## 8.5 Training lifecycle

1. Define the environment and observation schema.
2. Define the legal action space.
3. Implement deterministic test scenarios.
4. Verify the reward function.
5. Establish heuristic and fixed-headway baselines.
6. Train on simple scenarios.
7. Introduce more complex scenarios through curriculum learning.
8. Evaluate across held-out scenario seeds.
9. Compare against baselines.
10. Save the model, configuration, and evaluation report.

## 8.6 Action masking

The environment must reject or mask invalid actions.

For example, a simulated vehicle should not be permitted to perform an action that is not supported by the environment's defined operating rules.

```mermaid
flowchart TD
    A[Policy proposes action] --> B[Action Mask]
    B --> C{Action legal?}
    C -->|Yes| D[Apply to simulation]
    C -->|No| E[Reject or replace]
    E --> F[Record invalid action]
    F --> G[Use safe fallback]
    G --> D
```

The action space must be explicitly documented. Any action that cannot be safely and accurately modeled should be excluded.

---

# PAGE 09 — REWARD FUNCTION AND OBJECTIVES

## 9.1 Reward design

A reinforcement-learning agent optimizes the reward it receives. Poor reward design can produce strategies that improve a narrow metric while damaging overall service quality.

TransitTwin should use a multi-objective reward that represents several dimensions of service.

A conceptual reward is:

\[
R_t =
-w_1 W_t
-w_2 H_t
-w_3 B_t
-w_4 S_t
-w_5 U_t
\]

Where:

- \(W_t\): passenger waiting-time cost.
- \(H_t\): headway imbalance cost.
- \(B_t\): bunching penalty.
- \(S_t\): short-turn or service-disruption cost.
- \(U_t\): stranded-passenger or unserved-demand cost.

The \(w_i\) terms are configurable weights.

This is a research formulation, not a claim that a particular set of weights has been validated.

## 9.2 Passenger waiting-time cost

A simplified waiting-time term can be estimated from modeled passenger arrivals and service events.

If \(q_j\) passengers are waiting at stop \(j\), a simplified accumulated waiting cost over a time step could be:

\[
W_t = \sum_j q_j(t)\Delta t
\]

This is only meaningful when the simulation's passenger queue model has a defined interpretation.

## 9.3 Headway imbalance

Let \(h_i\) be the observed simulated headway and \(h^*\) the target headway.

\[
H_t =
\sum_i |h_i-h^*|
\]

A variance-based alternative is:

\[
H_t =
\frac{1}{n}
\sum_i (h_i-\bar h)^2
\]

The evaluation report should state which definition is used.

## 9.4 Bunching penalty

One possible bunching penalty is:

\[
B_t =
\sum_i \max(0,h_{min}-h_i)^2
\]

Where \(h_{min}\) is a configured minimum spacing threshold.

This should not be confused with a complete operational bunching model.

## 9.5 Reward normalization

The terms may operate on different numerical scales. Reward normalization and coefficient selection should be documented.

A poorly scaled reward may cause the agent to optimize one term while ignoring the rest.

For this reason, every experiment should record:

- Reward formula version.
- Coefficient values.
- Normalization method.
- Component-level reward averages.
- Total return.
- Safety or action-validity statistics.

## 9.6 Reward transparency in the UI

The Decision Lab should show not only the total reward but also its components.

For example:

| Reward component | Simulation result |
|---|---:|
| Waiting-time cost | Model output |
| Headway imbalance | Model output |
| Bunching penalty | Model output |
| Service interruption cost | Model output |
| Unserved-demand cost | Model output |
| Total reward | Calculated result |

The application should avoid presenting a high reward as proof of real-world service improvement.

---

# PAGE 10 — SIMULATION ENVIRONMENT

## 10.1 Purpose

The simulation environment is the computational world in which policies are evaluated.

It maintains:

- Simulation time.
- Vehicle positions.
- Route and stop relationships.
- Passenger queues.
- Headways.
- Segment travel times.
- Dwell times.
- Disruption state.
- Agent observations.
- Applied actions.
- Evaluation metrics.

## 10.2 Simulation step

A simulation step should follow a predictable sequence:

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant API as FastAPI
    participant SIM as Simulation Engine
    participant ENV as Environment
    participant POL as Policy
    participant MET as Metrics

    UI->>API: Request next simulation step
    API->>SIM: Validate request
    SIM->>ENV: Read current state
    ENV-->>SIM: State and observations
    SIM->>POL: Request candidate actions
    POL-->>SIM: Candidate actions
    SIM->>ENV: Validate and apply actions
    ENV->>ENV: Advance simulated time
    ENV->>MET: Calculate metrics
    MET-->>SIM: Metric update
    SIM-->>API: Updated state
    API-->>UI: JSON response
```

## 10.3 State-transition formulation

A simulation can be represented as:

\[
s_{t+1}=f(s_t,a_t,\omega_t)
\]

Where:

- \(s_t\): current system state.
- \(a_t\): validated action.
- \(\omega_t\): stochastic inputs or environmental events.
- \(f\): simulation transition function.

The transition function should be deterministic when stochastic inputs are fixed by a recorded random seed.

## 10.4 Time management

The environment should support:

- Paused state.
- Single-step progression.
- Continuous progression.
- Reset.
- Scenario initialization.
- Speed control.
- Reproducible seeded runs.

The actual elapsed wall-clock time should be distinct from simulated time.

## 10.5 Vehicle state

A vehicle record can include:

```json
{
  "vehicle_id": "vehicle_001",
  "route_id": "504",
  "direction": "eastbound",
  "current_segment": "segment_012",
  "progress": 0.45,
  "status": "in_transit",
  "simulated_speed": 18.0,
  "delay_seconds": 0,
  "source": "simulation"
}
```

This is illustrative synthetic state, not a live TTC vehicle record.

## 10.6 Reproducibility

Every experiment should record:

- Initial state.
- Simulation version.
- Scenario configuration.
- Policy identifier.
- Random seed.
- Time-step size.
- Number of episodes.
- Data version.

Without these fields, it becomes difficult to reproduce or compare an experiment.

---

# PAGE 11 — SUMO AND MICROSCOPIC SIMULATION

## 11.1 Why SUMO?

Simulation of Urban MObility (SUMO) is an open-source microscopic traffic simulator.

It can provide more detailed vehicle movement and traffic interactions than a simplified corridor model.

TraCI provides an interface for interacting with a running SUMO simulation.

In TransitTwin, SUMO is an optional research integration. It should be treated as a separate simulation adapter rather than a requirement for every frontend demo.

## 11.2 Integration architecture

```mermaid
flowchart TB
    TT[TransitTwin Orchestrator]
    AD[SUMO Adapter]
    TR[TraCI Interface]
    SUMO[SUMO Simulation]
    NET[Network and Route Files]
    RES[Simulation Results]

    TT --> AD
    AD <--> TR
    TR <--> SUMO
    NET --> SUMO
    SUMO --> RES
    RES --> AD
    AD --> TT
```

## 11.3 SUMO data requirements

A calibrated corridor simulation may require:

- Road network geometry.
- Transit route definitions.
- Stop locations.
- Vehicle types.
- Vehicle schedules.
- Demand or vehicle flow assumptions.
- Signal information where relevant.
- Travel-time comparison data.
- Validation scenarios.

## 11.4 Calibration

A SUMO network should not be described as a calibrated Toronto corridor merely because its map resembles one.

Calibration should compare relevant simulated outputs against observed data, where available.

Potential calibration targets:

| Parameter | Possible comparison |
|---|---|
| Segment travel time | Observed travel-time distribution |
| Stop dwell time | Available operational observations |
| Traffic flow | Available traffic-count data |
| Vehicle spacing | Observed headways |
| Queue behavior | Suitable observed queue measurements |

## 11.5 Adapter interface

The simulation core should communicate with SUMO through an adapter.

The adapter should provide consistent methods such as:

- `initialize(config)`
- `reset(seed)`
- `get_state()`
- `step(actions)`
- `close()`

These are interface design recommendations. Exact method names should be aligned with the implementation.

## 11.6 Fallback mode

The application should remain usable without SUMO.

A simplified simulation backend can support interface development, demonstrations, and early algorithm testing.

The UI should disclose which simulation backend is active.

---

# PAGE 12 — SCENARIO STUDIO AND DISRUPTION ENGINE

## 12.1 Scenario Studio

Scenario Studio allows researchers to construct controlled experiments.

A scenario defines:

- Corridor configuration.
- Demand profile.
- Starting vehicle distribution.
- Disruption type.
- Disruption location.
- Disruption duration.
- Simulation seed.
- Policy selection.
- Simulation horizon.

## 12.2 Scenario categories

| Scenario | Research question |
|---|---|
| Normal weekday | How does the policy behave under typical modeled conditions? |
| Peak demand | How sensitive is coordination to increased demand? |
| Uneven demand | Can the system respond to spatially variable demand? |
| Vehicle delay | How does a delay affect downstream headways? |
| Stop disruption | How does an unavailable stop affect service? |
| Segment slowdown | What happens when travel time increases? |
| Demand surge | Can the policy respond to a sudden demand increase? |
| Compound disruption | How do multiple modeled events interact? |

## 12.3 Scenario lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validating
    Validating --> Ready: Valid configuration
    Validating --> Draft: Validation errors
    Ready --> Running
    Running --> Completed
    Running --> Failed
    Completed --> Archived
    Failed --> Archived
    Archived --> [*]
```

## 12.4 Scenario configuration example

```json
{
  "scenario_id": "peak_demand_demo_01",
  "name": "Peak Demand Demonstration",
  "description": "Illustrative synthetic demand increase.",
  "corridor_id": "504_demo",
  "data_mode": "synthetic",
  "random_seed": 42,
  "duration_minutes": 120,
  "demand_multiplier": 1.4,
  "disruptions": [
    {
      "type": "segment_slowdown",
      "segment_id": "segment_012",
      "start_minute": 35,
      "duration_minutes": 15,
      "severity": 0.4
    }
  ]
}
```

All values are illustrative. They are not calibrated predictions about actual TTC service.

## 12.5 Scenario validation

The system should validate:

- Corridor identifiers.
- Segment and stop references.
- Time ranges.
- Numeric bounds.
- Disruption compatibility.
- Required simulation settings.
- Policy availability.

Invalid scenarios must not be silently accepted.

---

# PAGE 13 — BASELINE POLICIES AND AI DECISIONS

## 13.1 Why baselines matter

A reinforcement-learning policy should not be evaluated in isolation.

It should be compared with simpler policies that establish a meaningful reference.

Recommended baselines include:

**No-intervention baseline:** The simulation follows its configured schedule or default rules.

**Fixed-headway baseline:** Decisions use a configured target spacing.

**Rule-based heuristic:** Decisions are triggered by transparent thresholds.

**Random legal policy:** A diagnostic baseline that selects from legal actions randomly, where this is meaningful and safe in simulation.

**Trained learning policy:** Used only after training and independent evaluation have been completed.

## 13.2 Policy interface

A policy should have a consistent contract:

```python
class Policy:
    def reset(self, seed=None):
        """Reset policy-specific state."""

    def act(self, observation, legal_actions):
        """Return a candidate legal action."""

    def metadata(self):
        """Return policy identity and configuration."""
```

This is an interface illustration. The actual project implementation may use a different class structure.

## 13.3 Decision lifecycle

```mermaid
flowchart TD
    A[Environment State] --> B[Observation Builder]
    B --> C[Policy]
    C --> D[Candidate Action]
    D --> E[Legality Validation]
    E --> F{Valid?}
    F -->|Yes| G[Simulation Transition]
    F -->|No| H[Fallback / Reject]
    H --> G
    G --> I[Metrics and Explanation]
    I --> J[Frontend Visualization]
```

## 13.4 Explainability record

A decision record should include:

```json
{
  "decision_id": "decision_demo_001",
  "policy_id": "heuristic_v1",
  "agent_id": "vehicle_001",
  "observation_timestamp": 1200,
  "candidate_action": "hold_simulation",
  "action_valid": true,
  "reason_codes": [
    "HEADWAY_WITHIN_CONFIGURED_RANGE"
  ],
  "model_status": "heuristic_demo"
}
```

The action is illustrative, and the record does not represent an actual TTC instruction.

## 13.5 Model status labels

Use consistent terms:

- `HEURISTIC`
- `STATISTICAL_BASELINE`
- `TRAINING`
- `TRAINED_UNVALIDATED`
- `EVALUATED`
- `RESEARCH_ONLY`
- `DEMO_SYNTHETIC`

A checkpoint existing on disk does not prove that a model is effective.

---

# PAGE 14 — EXPERIMENT MANAGEMENT AND MODEL GOVERNANCE

## 14.1 Experiment registry

TransitTwin should record every research experiment in a structured registry.

A registry entry should include:

| Field | Purpose |
|---|---|
| `experiment_id` | Unique identifier |
| `experiment_name` | Human-readable name |
| `policy_id` | Policy being evaluated |
| `model_version` | Model or code version |
| `dataset_id` | Input dataset |
| `scenario_id` | Scenario configuration |
| `random_seed` | Reproducibility |
| `started_at` | Execution timestamp |
| `completed_at` | Completion timestamp |
| `metrics` | Evaluation results |
| `status` | Queued, running, completed, failed |

## 14.2 Experiment lifecycle

```mermaid
flowchart TD
    A[Experiment Configuration] --> B[Configuration Validation]
    B --> C[Register Experiment]
    C --> D[Initialize Dataset and Scenario]
    D --> E[Run Baseline]
    E --> F[Run Candidate Policy]
    F --> G[Aggregate Metrics]
    G --> H[Compare Results]
    H --> I[Store Report]
    I --> J[Research Review]
```

## 14.3 Model registry

A model record should include:

- Model name.
- Model type.
- Architecture version.
- Training dataset.
- Feature schema.
- Training configuration.
- Checkpoint checksum.
- Training duration.
- Validation metrics.
- Test metrics.
- Known limitations.
- Approval status.

## 14.4 SQLite

SQLite is suitable for a local research registry and demo deployment.

It can store:

- Experiment metadata.
- Scenario configurations.
- Metric summaries.
- Model metadata.
- Run status.
- Audit events.

Large datasets and model checkpoints should be stored separately, with stable references and checksums.

## 14.5 Model governance

The platform should distinguish:

1. Model exists.
2. Model trains successfully.
3. Model converges.
4. Model performs better than a baseline.
5. Model generalizes to unseen scenarios.
6. Model has been reviewed for limitations.

These are different milestones.

A successful training run is not equivalent to operational readiness.

---

# PAGE 15 — EVALUATION FRAMEWORK

## 15.1 Evaluation dimensions

TransitTwin evaluates policies using multiple metrics.

| Dimension | Example measure |
|---|---|
| Passenger experience | Modeled waiting time |
| Service regularity | Headway deviation |
| Bunching | Frequency or severity of close-following events |
| Reliability | Travel-time variability |
| Demand service | Modeled unmet demand |
| Robustness | Performance under disruptions |
| Policy safety | Invalid-action rate |
| Computational efficiency | Runtime per simulation step |

## 15.2 Comparison protocol

A fair policy comparison should use:

- The same scenario definitions.
- Equivalent starting conditions.
- Matched random seeds where appropriate.
- The same simulation duration.
- The same metric definitions.
- Multiple independent runs.
- Held-out evaluation scenarios.

## 15.3 Aggregate metrics

For \(N\) experimental runs:

\[
\bar{x}=\frac{1}{N}\sum_{i=1}^{N}x_i
\]

Sample standard deviation:

\[
s =
\sqrt{
\frac{1}{N-1}
\sum_{i=1}^{N}(x_i-\bar{x})^2
}
\]

Reports should include variability, not just a single best run.

## 15.4 Relative improvement

For a metric where lower is better:

\[
I =
\frac{M_{baseline}-M_{candidate}}
{M_{baseline}}\times100\%
\]

For a metric where higher is better:

\[
I =
\frac{M_{candidate}-M_{baseline}}
{M_{baseline}}\times100\%
\]

The report must state which direction is desirable.

A percentage improvement should not be calculated when the denominator makes the result misleading.

## 15.5 Robustness evaluation

Evaluate across scenario families rather than a single favorable scenario.

```mermaid
flowchart TB
    P[Candidate Policy] --> N[Normal Demand]
    P --> D[Peak Demand]
    P --> V[Vehicle Delay]
    P --> S[Stop Disruption]
    P --> C[Compound Disruption]

    N --> R[Aggregate Evaluation]
    D --> R
    V --> R
    S --> R
    C --> R

    R --> Q[Performance and Variability]
    Q --> F[Research Findings]
```

## 15.6 Reporting requirements

Every report should include:

- Experiment identifier.
- Date and software version.
- Data provenance.
- Scenario parameters.
- Policy status.
- Number of runs.
- Random seeds.
- Metric definitions.
- Results and variability.
- Failed or excluded runs.
- Interpretation and limitations.

---

# PAGE 16 — BACKEND API AND REALTIME COMMUNICATION

## 16.1 API design

The backend exposes application and simulation capabilities to the frontend.

The existing demo foundation includes operations for reading state, advancing the simulation, resetting, selecting scenarios, and changing simulation mode. Exact route names and payloads should follow the API implementation in the repository.

A logical API surface is:

| Operation | Purpose |
|---|---|
| Read state | Return current simulation state |
| Advance tick | Progress simulated time |
| Reset | Restore initial state |
| Select scenario | Load a configured scenario |
| Set mode | Change supported simulation mode |
| Health check | Report service availability |
| Experiment create | Register a research run |
| Experiment read | Retrieve experiment metadata |
| Metrics read | Retrieve evaluation results |

## 16.2 Example endpoint contract

The following table is a proposed interface description. Confirm actual paths in the current FastAPI router before treating them as exact.

| Method | Example path | Description |
|---|---|---|
| `GET` | `/api/state` | Current simulation state |
| `POST` | `/api/tick` | Advance one or more simulation steps |
| `POST` | `/api/reset` | Reset the demo simulation |
| `POST` | `/api/scenario` | Load scenario configuration |
| `POST` | `/api/mode` | Change supported simulation mode |
| `GET` | `/health` | Health check |
| `WS` | `/ws` | Stream state updates |

## 16.3 Example state response

```json
{
  "simulation_time": 1200,
  "status": "running",
  "scenario_id": "weekday_demo",
  "data_mode": "synthetic",
  "vehicles": [],
  "metrics": {
    "mean_headway": null,
    "mean_waiting_time": null,
    "bunching_events": 0
  },
  "model_status": "heuristic_demo"
}
```

Empty arrays and `null` values are preferable to inventing measurements.

## 16.4 WebSocket flow

```mermaid
sequenceDiagram
    participant F as Frontend
    participant W as WebSocket Endpoint
    participant S as Simulation Service

    F->>W: Connect
    W->>S: Subscribe to state
    S-->>W: Initial state
    W-->>F: State message
    loop While connected
        S-->>W: Simulation update
        W-->>F: Serialized update
    end
    F->>W: Disconnect
```

## 16.5 API validation

All incoming requests should be validated.

Validation should cover:

- Required identifiers.
- Numeric limits.
- Scenario compatibility.
- Supported modes.
- Simulation state.
- Request size.
- Time-step bounds.

## 16.6 Error responses

An error response should provide a stable error code and a human-readable message.

```json
{
  "error": {
    "code": "INVALID_SCENARIO",
    "message": "The scenario references an unknown segment.",
    "details": {
      "segment_id": "segment_unknown"
    }
  }
}
```

Do not expose secrets, stack traces, or private configuration values in API responses.

---

# PAGE 17 — FRONTEND AND USER EXPERIENCE

## 17.1 Product interface

TransitTwin should feel like a premium research and operations workspace rather than a generic dashboard.

The visual language should communicate precision, network intelligence, and complex systems engineering.

Suggested visual foundation:

| Element | Direction |
|---|---|
| Primary background | Midnight navy |
| Secondary surfaces | Deep blue-grey |
| Primary accent | Electric cyan |
| Secondary accent | Violet |
| Positive status | Emerald |
| Warning status | Amber |
| Main typography | Inter or similar |
| Technical labels | IBM Plex Mono or similar |
| Charts | High-contrast, restrained |
| Maps | Dark network visualization |

## 17.2 Main application modules

### Command Centre

The Command Centre provides a high-level overview of the active simulation.

It should show:

- Active corridor.
- Current simulated time.
- Vehicles in the simulation.
- Scenario name.
- Simulation mode.
- Data provenance.
- Key performance metrics.
- Current disruption indicators.

### Transit Network View

The network view should visualize:

- Stops.
- Segments.
- Direction.
- Vehicle positions.
- Transfer connections.
- Disruption locations.
- Headway or delay overlays.

Every visualization should distinguish observed and simulated data.

### Scenario Studio

Scenario Studio should allow users to:

- Select a corridor.
- Define demand profiles.
- Configure disruptions.
- Set a random seed.
- Select a baseline or candidate policy.
- Preview scenario validity.
- Start and reset experiments.

### AI Decision Lab

The Decision Lab should display:

- Policy identity.
- Model status.
- Agent observations.
- Candidate actions.
- Action validation.
- Reason codes.
- Reward components.
- Policy comparison.

### Analytics

The analytics view should provide:

- Headway distributions.
- Waiting-time estimates.
- Bunching indicators.
- Travel-time distributions.
- Scenario comparisons.
- Experiment history.

### Data Observatory

The Data Observatory should show:

- Source type.
- Data freshness.
- Dataset identifier.
- Validation status.
- Missing values.
- Quality flags.
- Synthetic-data warnings.

## 17.3 Frontend component hierarchy

```mermaid
flowchart TD
    APP[App Shell]
    NAV[Navigation]
    TOP[Top Status Bar]
    ROUTER[Page Router]

    APP --> NAV
    APP --> TOP
    APP --> ROUTER

    ROUTER --> CMD[Command Centre]
    ROUTER --> MAP[Network View]
    ROUTER --> SCN[Scenario Studio]
    ROUTER --> LAB[Decision Lab]
    ROUTER --> ANA[Analytics]
    ROUTER --> OBS[Data Observatory]

    CMD --> KPI[Metric Cards]
    CMD --> LIVE[Simulation Status]
    CMD --> ALERT[Disruption Panel]

    MAP --> GRAPH[Network Canvas]
    MAP --> LEGEND[Map Legend]

    LAB --> AGENTS[Agent Inspector]
    LAB --> POLICY[Policy Status]
    LAB --> REWARD[Reward Breakdown]

    ANA --> CHARTS[Chart Components]
    ANA --> COMPARE[Experiment Comparison]
```

## 17.4 UI state management

The frontend should distinguish:

- UI state.
- API state.
- Simulation state.
- Scenario configuration.
- Experiment state.

The application should avoid duplicating backend-owned simulation state unnecessarily.

Use typed interfaces for API responses and show loading, empty, error, and stale-data states.

## 17.5 Accessibility and responsiveness

The interface should support:

- Keyboard navigation.
- Visible focus indicators.
- Readable contrast.
- Responsive layouts.
- Reduced-motion preferences.
- Accessible chart descriptions.
- Tooltips that do not carry essential information exclusively.

---

# PAGE 18 — DEVELOPMENT SETUP AND EXECUTION

## 18.1 Prerequisites

Recommended development environment:

- Node.js compatible with the frontend package configuration.
- npm.
- Python 3.10 or the version specified by backend dependencies.
- Git.
- A modern browser.
- Optional SUMO installation for microscopic simulation research.

The exact supported versions should be pinned and documented in the repository.

## 18.2 Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd TransitTwin
```

Replace the placeholder with the actual repository URL.

## 18.3 Frontend setup

```bash
cd frontend
npm install
npm run dev
```

For a production build:

```bash
npm run build
```

If the project uses a different package manager, follow its lockfile and scripts.

## 18.4 Backend setup

From the repository root:

```bash
cd backend

python -m venv .venv
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the API using the actual application module path. For a conventional FastAPI layout, the command may resemble:

```bash
uvicorn app.main:app --reload
```

If the project uses a different module path, adjust the command accordingly.

## 18.5 Environment configuration

Create a local `.env` file from `.env.example` when provided.

Example configuration:

```dotenv
APP_ENV=development
API_HOST=127.0.0.1
API_PORT=8000

DATA_MODE=synthetic
SIMULATION_SEED=42
SIMULATION_STEP_SECONDS=10

DATABASE_URL=sqlite:///./transittwin.db

ENABLE_SUMO=false
ENABLE_REALTIME_FEEDS=false
```

These are illustrative configuration names. The actual application should define and validate its supported environment variables.

Do not commit secrets or private API credentials.

## 18.6 Run both services

Typical local development layout:

```mermaid
flowchart LR
    B[Browser]
    F[Vite Frontend<br/>Development Port]
    A[FastAPI Backend<br/>API Port]
    DB[(Local SQLite)]

    B --> F
    F --> A
    A --> DB
```

The frontend should be configured with the backend base URL through an environment setting.

## 18.7 Troubleshooting

| Symptom | Check |
|---|---|
| Frontend will not start | Node version, package scripts, dependencies |
| API connection fails | Backend process, API URL, CORS |
| Empty network view | Dataset loading and graph construction |
| No vehicles appear | Scenario initialization and simulation state |
| WebSocket disconnects | Endpoint URL and backend logs |
| Experiment fails | Configuration validation and backend error |
| SUMO unavailable | Installation, path, network files, TraCI setup |
| Missing metrics | Simulation instrumentation and metric definitions |

---

# PAGE 19 — TESTING, SECURITY, AND RELIABILITY

## 19.1 Testing strategy

TransitTwin should use several levels of testing.

**Unit tests:** Validate individual functions such as parsing, feature computation, reward calculation, and action masking.

**Integration tests:** Validate data ingestion, API behavior, simulation progression, and experiment registration.

**Simulation tests:** Validate that state transitions behave as expected under controlled scenarios.

**Frontend tests:** Validate important user interactions, data states, and visual components.

**Research tests:** Validate model input schemas, training reproducibility, and evaluation procedures.

## 19.2 Example test plan

| Test | Expected result |
|---|---|
| Parse valid GTFS archive | Normalized dataset produced |
| Missing required GTFS file | Clear validation error |
| Unknown stop reference | Referential-integrity warning |
| Reset simulation | Initial state restored |
| Advance simulation | Time and state progress |
| Invalid scenario | Request rejected |
| Illegal policy action | Action rejected or safely handled |
| Fixed seed | Reproducible stochastic initialization |
| Save experiment | Registry record created |
| Load absent checkpoint | Explicit model-unavailable status |

## 19.3 Testing commands

Use the scripts actually declared in the repository. Common examples include:

```bash
# Backend
pytest

# Frontend
npm run test

# Frontend production build
npm run build
```

The project should document which commands are available and which tests have actually passed.

## 19.4 Security principles

- Do not commit API keys.
- Validate imported files.
- Limit upload sizes.
- Avoid unsafe archive extraction.
- Validate API parameters.
- Apply appropriate CORS settings.
- Protect write operations if a multi-user deployment is introduced.
- Avoid exposing filesystem paths.
- Sanitize user-provided labels and text.
- Record administrative changes where appropriate.

## 19.5 Operational safety boundary

TransitTwin is a research and simulation tool.

It must not:

- Send commands to real TTC vehicles.
- Change real signals or switches.
- Dispatch or reroute real vehicles.
- Issue instructions to transit operators.
- Represent an experimental policy as approved operating guidance.
- Treat passenger-sensitive or private payment information as a default data source.

Any future real-world integration must remain separately reviewed, authorized, and outside the experimental control loop described here.

## 19.6 Failure handling

The system should fail visibly and safely.

If a model is unavailable, the platform should show that status.

If a live feed is stale, the platform should mark it stale.

If an experiment fails, the registry should record the failure.

If a scenario is invalid, the application should explain why it cannot run.

Silently substituting synthetic data for missing live data is not acceptable unless the change is explicit and visible.

---

# PAGE 20 — RESEARCH ROADMAP, CONTRIBUTIONS, AND REFERENCES

## 20.1 Research roadmap

### Phase 1 — Stable simulation foundation

- Validate the corridor representation.
- Document entities and state transitions.
- Establish repeatable simulation seeds.
- Add deterministic test scenarios.
- Verify vehicle and stop visualization.
- Confirm the demo API contract.

### Phase 2 — Data pipeline

- Validate GTFS static ingestion.
- Improve identifier and time validation.
- Add data provenance.
- Normalize realtime observations where available.
- Build data-quality reporting.
- Clearly separate synthetic and observed data.

### Phase 3 — Forecasting

- Define demand and travel-time targets.
- Establish statistical baselines.
- Prepare time-aware datasets.
- Train candidate forecasting models.
- Evaluate against held-out data.
- Add model metadata and uncertainty reporting.

### Phase 4 — Multi-agent reinforcement learning

- Stabilize the environment interface.
- Define observations and legal actions.
- Validate reward components.
- Establish heuristic baselines.
- Implement MAPPO training.
- Save checkpoints and training metadata.
- Test across held-out scenarios.

### Phase 5 — SUMO research integration

- Obtain or construct a suitable network.
- Validate routes and stop locations.
- Configure transit vehicles.
- Connect through TraCI.
- Compare travel-time and movement behavior.
- Calibrate against suitable observational data.

### Phase 6 — Research-grade experiment platform

- Add experiment configuration versioning.
- Improve result comparison.
- Add reproducible reports.
- Add robustness and sensitivity analysis.
- Improve decision explanations.
- Document model limitations and evaluation results.

## 20.2 Milestone acceptance criteria

| Milestone | Acceptance criteria |
|---|---|
| Corridor foundation | Stops, segments, and direction are validated |
| Data ingestion | Parser produces validation report |
| Simulation | Repeated seeded runs are reproducible |
| Baseline evaluation | Metrics are documented and repeatable |
| Forecasting | Held-out evaluation report exists |
| MAPPO training | Checkpoint and training metadata exist |
| MARL comparison | Candidate compared with baselines |
| SUMO integration | Network and route assumptions documented |
| Research release | Installation, tests, limitations, and results documented |

## 20.3 Contribution guidelines

Contributions should be focused, testable, and documented.

A recommended contribution workflow:

1. Open or select an issue.
2. Identify the affected module.
3. Describe the change.
4. Add or update tests.
5. Document new configuration values.
6. Verify the relevant commands.
7. Submit a pull request with evidence.

### Suggested pull-request checklist

- [ ] Change has a clear purpose.
- [ ] Relevant tests were added or updated.
- [ ] Existing behavior was checked.
- [ ] Data provenance remains intact.
- [ ] Synthetic data is labelled.
- [ ] Model status is represented accurately.
- [ ] No secrets were added.
- [ ] Documentation is updated.
- [ ] No real vehicle-control capability was introduced.

## 20.4 Research questions for future work

Potential future research questions include:

1. How does local vehicle coordination compare with centralized dispatch heuristics?
2. How sensitive is MARL performance to demand-estimation errors?
3. Does graph-based forecasting improve decisions over a statistical baseline?
4. How does reward weighting change the balance between waiting time and service regularity?
5. How robust are learned policies to unseen disruption types?
6. How does simulation fidelity affect conclusions about policy performance?
7. Can the system identify when it lacks enough information to make a reliable recommendation?
8. What trade-offs emerge between computational efficiency and policy performance?

## 20.5 Known limitations

The following limitations should remain visible in project documentation until resolved:

- A demo interface is not proof of a calibrated digital twin.
- Synthetic demand is not actual passenger-count data.
- Dwell time is not an exact passenger-count measurement.
- A statistical forecast is not an ST-GNN.
- An ST-GNN architecture without a validated checkpoint is not a trained forecasting system.
- A MAPPO implementation scaffold is not a trained or validated policy.
- SUMO integration does not imply a calibrated Toronto network.
- GTFS parsing does not imply a complete live TTC integration.
- A simulated improvement does not prove a real-world service improvement.
- A successful experiment does not establish operational safety.

## 20.6 References and technical foundations

The project draws on the following technical standards, tools, and research areas. Consult their official documentation and original research when implementing or extending the corresponding modules.

**Transit data**

- [GTFS Schedule Reference](https://gtfs.org/documentation/schedule/reference/)
- [GTFS-Realtime Reference](https://gtfs.org/documentation/realtime/reference/)

**Microscopic simulation**

- [SUMO Documentation](https://sumo.dlr.de/docs/)
- [TraCI Documentation](https://sumo.dlr.de/docs/TraCI.html)

**Backend and frontend**

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Vite Documentation](https://vite.dev/guide/)

**Reinforcement learning**

- [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347)
- [The TorchRL Documentation](https://pytorch.org/rl/)
- [PettingZoo Multi-Agent Reinforcement Learning Environments](https://pettingzoo.farama.org/)

**Graph learning**

- [PyTorch Geometric Documentation](https://pytorch-geometric.readthedocs.io/)
- [Deep Learning on Graphs: A Survey](https://arxiv.org/abs/1812.04202)

The use of any library or method should be reflected in the actual dependency files and implementation documentation.

---

# APPENDIX A — DOMAIN MODEL

A simplified domain model:

```mermaid
classDiagram
    class TransitNetwork {
        +network_id
        +name
        +routes
        +stops
    }

    class Route {
        +route_id
        +short_name
        +mode
        +direction
    }

    class Stop {
        +stop_id
        +name
        +latitude
        +longitude
    }

    class Segment {
        +segment_id
        +from_stop
        +to_stop
        +distance
    }

    class Vehicle {
        +vehicle_id
        +route_id
        +position
        +status
    }

    class Scenario {
        +scenario_id
        +name
        +seed
        +duration
    }

    class Experiment {
        +experiment_id
        +policy_id
        +status
        +metrics
    }

    class Policy {
        +policy_id
        +policy_type
        +version
    }

    TransitNetwork "1" --> "*" Route
    TransitNetwork "1" --> "*" Stop
    Route "1" --> "*" Segment
    Route "1" --> "*" Vehicle
    Scenario "1" --> "*" Experiment
    Policy "1" --> "*" Experiment
```

# APPENDIX B — METRIC DICTIONARY

A metric should have a name, unit, definition, and data provenance.

| Metric | Definition | Unit | Direction |
|---|---|---|---|
| Mean headway | Average time spacing between modeled vehicles | Minutes | Context-dependent |
| Headway deviation | Difference from configured target | Minutes | Lower |
| Modeled waiting time | Estimated time spent waiting in the simulation | Minutes | Lower |
| Bunching events | Count under a documented threshold rule | Events | Lower |
| Segment travel time | Time to traverse a modeled segment | Minutes | Context-dependent |
| Unserved demand | Modeled demand not served within a defined horizon | Passengers or model units | Lower |
| Invalid-action rate | Invalid candidate actions divided by total candidate actions | Percentage | Lower |
| Episode return | Accumulated reward | Reward units | Higher, within same definition |

Metric definitions must remain consistent between experiments.

# APPENDIX C — EXAMPLE EXPERIMENT CONFIGURATION

```yaml
experiment:
  name: "504 King Coordination Baseline"
  version: "0.1"

network:
  corridor_id: "504_demo"
  source_type: "synthetic"
  network_version: "demo_v1"

simulation:
  seed: 42
  duration_minutes: 120
  step_seconds: 10

scenario:
  demand_profile: "weekday_peak_demo"
  disruptions: []

policy:
  baseline: "heuristic_v1"
  candidate: null

evaluation:
  episodes: 10
  metrics:
    - mean_headway
    - headway_deviation
    - modeled_waiting_time
    - bunching_events
    - invalid_action_rate

provenance:
  synthetic: true
  calibration_status: "not_calibrated"
```

This is a starting template. The application must validate it against its supported configuration schema.

# APPENDIX D — RELEASE CHECKLIST

Before publishing a research release:

- [ ] Confirm repository installation instructions.
- [ ] Confirm frontend build.
- [ ] Run backend tests.
- [ ] Run frontend tests where configured.
- [ ] Verify API endpoints against actual routers.
- [ ] Verify all diagrams against the implementation.
- [ ] Verify configuration examples.
- [ ] Remove secrets and local data.
- [ ] Document data licenses.
- [ ] Document synthetic-data usage.
- [ ] Document model status.
- [ ] Document simulation limitations.
- [ ] Include reproducible experiment instructions.
- [ ] Add release notes.
- [ ] Confirm that no real vehicle-control connection exists.

---

## PROJECT SUMMARY

TransitTwin is a modular research environment for studying AI-assisted urban transit coordination.

Its architecture connects transit data engineering, graph representations, forecasting, microscopic simulation, multi-agent reinforcement learning, and reproducible evaluation.

The central engineering principle is to make each layer independently testable and each research result traceable to its data, configuration, and assumptions.

**TRANSITTWIN — THE INTELLIGENCE LAYER FOR URBAN MOBILITY.**

*SIMULATE. LEARN. COORDINATE. IMPROVE.*

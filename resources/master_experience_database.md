Rule: Avoid combining achievements. Preserve the project, purpose, tools and outcome of each achievement if they are combined.
Rule: The output should be a latex file, on the same format as the example (if provided)
Rule: Double parenthesis with product names are added at the end of some lines. They are there for context to make reasoning a bit easier. Skip mentioning those, unless directly relevant

# Master Experience & Skill Database

**Name:** Jørn Bøni Hofstad

**Title:** Software Engineer & Cybernetics M.Sc.

**Contact:** +47 94121127 | jorn.boni.hofstad@gmail.com | [LinkedIn](https://www.linkedin.com/in/joern-boeni-hofstad) | [GitHub](https://github.com/jornbh/)

**Citizenship:** Norwegian, Swiss

**Location & Mobility:** Currently based in Trondheim, Norway. **Open and willing to relocate** for suitable roles (e.g., Oslo, Swizerland, etc.).

**Education:**

- **M.Sc. Cybernetics and Robotics**, NTNU (2015–2020), GPA: 3.8 / 5.0

- **Exchange Semester**, EPFL (Spring 2019)


## Technical Skills Index

- **Programming Languages:** Rust, C++, C, Python, SQL, Bash, MATLAB/Simulink, LabVIEW

- **Cloud & DevOps:** Microsoft Azure (Functions, Container Apps), Docker, Terraform, Jenkins, GitHub Actions, Azure Pipelines, Git, WSL

- **Data & Observability:** PostgreSQL, SQLAlchemy, Grafana, KQL, perf

- **AI & Machine Learning Scope:**

  * *Practical / Industry:* Applied LLM agent architecture, agent sandboxing for tool execution, PostgreSQL-backed AI agent web applications.

  * *Academic / Coursework:* Reinforcement Learning (RL) methods and theoretical foundation (EPFL coursework).

- **Embedded & Testing:** System on Chip (SoC / MCUs), nRF series (including nRF54), FPGA-based platforms, Bare-metal USB communication, pytest, Cargo, Hardware-in-the-Loop (HIL)

- **Spoken Languages:** Norwegian (Native), English (Fluent), Swiss German (Fluent oral, A1–A2 written), French (A2)

- **Other:** Driver's License

## Work Experience Database

### Sopra Steria — Software Consultant (2025–present)

#### Core / Base Responsibilities

- Worked in an agile Scrum team developing and maintaining Python algorithms and infrastructure for automated trading on the energy futures market, enabling the customer to optimize specialist trading resources.

- Built and deployed serverless and containerized workloads on Microsoft Azure (Azure Functions, Azure Container Apps) with infrastructure defined using Terraform.

- Developed and maintained automated testing and underlying application code.

- Maintained version control and automated deployments through Git, WSL, and GitHub Actions.

#### High-Impact / Quantitative Metrics

- Automated dozens of trades daily on the energy futures market.

#### Niche — Quantitative & Trading Logic

- Developed algorithms for performing arbitrage without getting "legged."

- Implemented trade execution logic for opening/closing positions with minimal market impact.

- Engineered high-correctness, high-performance logic during critical execution phases to minimize risk of taking bad trades.

#### Niche — AI & Agentic Workflows

**AI-assisted development (Energy Trading Customer)**
- Built an LLM-assisted development workflow.
- Used sandboxed GH copilot agents with Docker/Podman
  to safely execute external tools.

**AI-assisted development (Trondheim Tech Port)**
- Used sandboxed agents during development.
- Developed a PostgreSQL-backed web application
  for analysing technology companies.
- Integrated Google BigQuery Data Agent as the
  final agent for SQL generation and data analysis.
- Coordinated external stakeholders and data
  providers to deliver the production-ready solution.

#### Niche — Data Engineering & Observability

- Expanded data and monitoring stacks using SQL, SQLAlchemy, Grafana, and KQL.

- Managed Azure monitoring workspaces and Grafana integration.

- Authored technical documentation and provided active mentoring and knowledge transfer across the team.

- Built data ingestion pipelines to populate database tables for Trondheim Tech Port, using nodejs ingestion pipelines and Google Cloud jobs to ensure reliable data intake.

### Nordic Semiconductor — Test Automation Engineer / Software Tester (2023–2025)

#### Core / Base Responsibilities

- Developed automated integration and unit tests for Nordic Semiconductor’s programming tools for the nRF series of System-on-Chips ((SoCs: nRF54H, nRF54L, nRF53 )) and microcontrollers ((MCUs: nRF52)).

- Built test suites on top of Nordic's internal test automation framework using `pytest` in Python and Bash.

- Tested firmware-update (DFU), device programming, memory manipulation, and device-management tools. ((nrfutil-device))

- Tracked functionality delivered to SW R&D teams using Jira and documented workflows in Confluence.

#### Niche — Hardware, FPGA & Hardware-in-the-Loop (HIL)

- Tested device programming and enumeration on physical hardware platforms and FPGA-based platforms used for prototyping unreleased hardware (including nRF series Bluetooth RF functionality). ((nrfutil-device))

- Configured bare-metal test environments required when deterministic USB communication was needed. ((nrfutil-device))

- Worked in close collaboration with software engineering teams and secure-domain firmware development teams to verify host-to-microcontroller interfaces. ((nrfutil-device))

#### Niche — Build Systems & Package Registries

- Resolved package dependency issues within the Rust Cargo build system.

- Created an internal package registry allowing developers inside Nordic Semiconductor to consume internal tool builds reliably. ((In Artifactory))

#### Niche — CI/CD & Infrastructure

- Established a Jenkins-based CI/CD system connected directly to dedicated hardware test rigs and FPGAs for automated building and testing. ((nRF boards were connected to the test rig, nrfutil-device was the SUT))

- Created custom Docker container images to provide repeatable Jenkins test runner nodes controlling the FPGAs.

- Provided instant automated testing feedback to improve developer efficiency and product confidence.

### Nordic Semiconductor — Software Developer (2020–2023)

#### Core / Base Responsibilities

- Developed and tested cross-platform developer tools for Windows, macOS, and Linux targeting nRF MCUs and nRF54-series SoCs.

- Worked primarily with multithreaded Rust, C++, and C, focusing on code readability, stable developer experience, and meeting strict performance criteria. Used as a part of the nRF Connect program, and the nRF connect for VSCode extension, downloaded more than 200K times. ((nrfutil-device, nrfutil-toolchain-manager and output of nrfutil-toolchain-bundler are parts of the extension))

- Tooling capabilities included enumerating devices, flashing firmware, bundling toolchains, and manipulating microcontroller memory. ((nrfutil-device))

#### High-Impact / Quantitative Performance Metrics

- Profiled CLI tools using `perf` and benchmarking to optimize user-input handling, reducing startup latency from **0.7s (0.5s) to 0.1s**. ((nrfutil-completion))

- Optimized execution time of build/tooling utilities, cutting runtime down from **30 minutes to 10 minutes**. ((nrfutil-toolchain-bundler))

- Optimized binary size for a power-estimation system in a cross-functional initiative, **halving its total size**. (nrfutil-npm, and (nrfutil-completion))

#### Niche — Interoperability & Legacy Code

- Contributed to a multi-team project integrating a portable Python installation into a Rust-based toolchain application and package manager. ((nrfutil-npm))

- Maintained and debugged multiprocess legacy C++ software utilities (e.g., `nrfjprog`).

#### Niche — CI/CD & Profiling

- Created and maintained cross-platform build and test pipelines across Azure Pipelines and Jenkins.

- Conducted memory usage, file access, and execution profiling across Linux and Windows environments.

### SINTEF Energy — Software Developer, Summer Intern (Summer 2019)

- Developed a Python translation tool to align outputs between short-term (SHOP) and long-term (Prodrisk) hydropower production optimization models.

- Standardized data formats across disparate reservoir drainage planning tools to enable direct model comparisons under fluctuating power market prices.

### Nordic Semiconductor — Software Developer, Summer Intern (Summer 2018)

- Developed a BLE mesh simulator and GUI in Python to estimate discovery time, packet loss, and throughput for star-topology BLE node configurations.

- Conducted empirical experiments with nRF51 boards to gather benchmark data on packet transmission, jitter, and discovery performance across varying node density and packet length parameters.

## Teaching Assistant Experience (NTNU)

- **TTK4145 — Real-time Programming (Spring 2020):** Guided students in designing a robust, fault-tolerant distributed system of model elevators operating over unreliable network layers and hardware.

- **TTK4215 — Adaptive Control (Fall 2019):** Assisted students with adaptive control design, parameter estimation algorithms, and online identification for uncertain dynamic systems.

- **TTK4115 — Linear System Theory (Fall 2018):** Guided students in controlling a model helicopter using multivariable linear regulators and Kalman filter sensor fusion in MATLAB/Simulink.

- **TTK4240 — Industrial Electronics (Fall 2017):** Assisted students in laboratory settings controlling an inverted pendulum using discrete angle encoders, electric motors, and custom non-linear controllers built in LabVIEW.

- **TDT4102 — Procedural & Object-Oriented Programming in C++ (Spring 2017):** Guided students in learning procedural and OOP principles in C++, pointer memory management, data structures, and debugging.

## Extracurricular & Other Experience

- **Social Committee Member (Nordic Semiconductor, 2022–present):** Organized and hosted internal company social events, board game nights, and social gatherings.

## Coursework & Academic Foundations (Selective / Role-Specific)

*Use only when relevant to target domains (e.g., robotics, control systems, embedded/real-time systems, or algorithms/performance).*

- **Robotics, Dynamics & Control:**

  * *TTK4130 (Modelling and Simulation):* Rigid-body kinematics/kinetics (rotations, Newton–Euler, Lagrange dynamics for mechanical systems/robots), ODE/DAE numerical simulation, Simulink/modelica-style modeling.

  * *TTK4115 (Linear System Theory):* State-space models, controllability/observability, LQR optimal control, Kalman/Extended Kalman filtering, stochastic signals.

  * *TTK4135 (Optimization and Control) & TTK4105 (Control Systems):* Feedback/feedforward control design, optimal control/optimization principles, and practical lab implementation.

  * *TTK4215 (Adaptive Control) & TTK4150 (Nonlinear Systems):* Adaptation/learning in uncertain dynamic systems and nonlinear system behavior.

  * *TTK4550 / TTK4555 (Cybernetics Specialization Project & Topic):* Independent/specialized cybernetics engineering work.

- **Embedded, Real-Time & Hardware Interfaces:**

  * *TTK4145 (Real-time Programming) & TTK4147 (Real-time Systems):* Concurrency, threads/processes, scheduling, synchronization, fault tolerance, and real-time software design.

  * *TTK4235 (Embedded Systems) & TTK4155 (Industrial & Embedded Computer Systems Design):* State machines, logic control, PLCs, and embedded/industrial system architecture.

  * *TDT4160 (Computers and Digital Technology), TFE4101 (Circuits & Digital Design) & TTK4240 (Industrial Electronics):* Hardware-software interface, interrupts/buses/memory/cache, assembly basics, digital circuits, and industrial instrumentation/actuators.

- **Algorithms, Computing & Quantitative Foundations:**

  * *TDT4120 (Algorithms and Data Structures), TDT4125 (Algorithm Design) & TDT4200 (Parallel Computing):* Data structures, algorithmic design/analysis, and parallel computation.

  * *TDT4102 (Procedural & OOP), TMA4100/4105/4115/4120 (Mathematics 1–4K), TMA4240 (Statistics) & TFY4115 (Physics):* C++ programming, multivariable/differential/linear/transform math, probability/statistics, and physical mechanics/electromagnetism.

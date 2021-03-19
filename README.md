# AgentMatrix

A comprehensive system for orchestrating, testing, and executing advanced AI agents using Large Language Models (LLMs), specialized tools, and low-level hardware abstractions.

AgentMatrix serves as the central hub for defining, managing, and deploying sophisticated AI agents capable of reasoning, interacting with external systems, and performing complex tasks that bridge the gap between advanced AI and physical/digital execution.

## 🌟 Features

*   **Advanced Agent Orchestration:** Seamlessly manage the lifecycle of multiple specialized AI agents, coordinating their actions and logic through the `src/agent_orchestration.py` module.
*   **LLM Integration:** Utilize powerful Large Language Models (`src/llm_orchestrator.py`) for reasoning, prompt-based execution, and complex task decomposition.
*   **Specialized Tool Execution:** Define and manage callable external tools and functionalities through the `src/core/tool_registry.py`, enabling agents to interact with physical abstractions.
*   **Hardware Abstraction:** Implement low-level interaction mechanisms via the hardware abstraction layer (`src/network/hardware_abstraction_layer.py`) for interfacing with physical systems.
*   **Network and System Communication:** Support robust network interactions (`src/network/netinfo.py`, `src/network/htcondor_launcher.py`) and asynchronous API delivery.
*   **Security and Validation:** Implement role-based access control (RBAC) and circuit breaker functionality (tested in various test suites) to ensure stable and reliable execution.
*   **Data Simulation and Benchmarking:** Includes capabilities for realistic data simulation (`market_data_simulator.py`) and performance measurement (`weight_streaming_benchmarks.py`).
*   **Context Compression:** Efficiently handle large context windows using custom compression utilities (`src/utils/compress_context.py`).

## 🏛️ Architecture

AgentMatrix is structured into core components covering orchestration, data services, network infrastructure, core agent logic, and extensive testing suites.

### Core Modules

*   **Orchestration Layer (`src/agent_orchestration.py`, `src/llm_orchestrator.py`):** The brain of the system, responsible for planning, state management, and connecting LLM outputs to tool calls.
*   **Core Logic (`src/core/`):** Contains shared functionality including `tool_registry.py` (tool management), `cross_agent.py` (inter-agent communication), and fundamental system roles (`police_logic.py`).
*   **API Services (`src/api/`):** Provides external interface handlers, including action execution services (`action_execution_service.py`) and general API helpers.
*   **Network & Hardware (`src/network/`):** Manages external communication and hardware interfaces, such as libvirt backend and specialized network launchers.
*   **Utilities (`src/utils/`):** Provides helper functions for context handling (`compress_context.py`), symbolic functions, and descriptive output analysis (`lm_head_helpers.py`).

### Configuration and Models

*   **Configuration (`config.toml`, `openai_config.py`, `rules_manifest.toml`):** Defines environment settings, agent rules, system behavior constraints, and external API key settings.
*   **Data Models (`src/db/webhook_models.py`):** Defines the necessary data structures for state synchronization and API communication.

## ⚙️ Setup and Installation

To set up and run AgentMatrix, follow these steps:

### Prerequisites

*   Python 3.x environment.
*   An instantiated Large Language Model configured to handle instruction following and tool output schema (e.g., via `openai_config.py`).

### 1. Clone Repository

```bash
git clone https://github.com/josephsmith682/AgentMatrix.git
cd AgentMatrix
```

### 2. Configure Environment

Edit the configuration files to define system rules, hardware targets, and API access. The configuration defines how the agents behave and what tools they can access:

*   Modify `config.toml`: Set global orchestration parameters and operational settings.
*   Modify `rules_manifest.toml`: Define constraints and operational mandates for specific agent roles.
*   Modify `openai_config.py`: Supply necessary LLM API keys and models.

### 3. Initialize Dependencies

Install required Python libraries (typically via the project's primary dependency file if available).

```bash
# Example requirement based on implied dependencies
pip install -r requirements.txt # Assuming a requirements file exists
```

### 4. Run Orchestration

Execute the primary orchestration logic from the main entry point scripts. The orchestration flow will activate the agent lifecycle starting via `src/agent_orchestration.py`.

```bash
python src/agent_orchestration.py
```

## 🤝 Contributing

We welcome contributions to AgentMatrix! Please open an issue or pull request detailing your changes. All new features and functional changes are strongly encouraged.

## 📚 Guide Reference

*   **Agents Guide (`agents_guide.md`):** Detailed definitions and responsibilities of each specialized agent running within the matrix.
*   **Library Management Guide (`library_management_guide.txt`):** Documentation on interacting with the specific libraries and hardware abstractions integrated into the system.
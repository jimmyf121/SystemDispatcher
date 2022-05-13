# SystemDispatcher

A sophisticated service orchestrator providing framework tools for high-throughput operations, database query parsing, and distributed state management.

SystemDispatcher acts as the central nervous system for complex data workflows, enabling efficient coordination of large-scale operations, robust database interactions, and effective distributed state management across high-throughput systems.

## ✨ Features

*   **High-Throughput Orchestration:** Framework components designed to manage and coordinate high-volume operational tasks.
*   **Advanced Database Parsing:** Specialized modules (`sql_parser`, `pgwire_parser`) for efficient parsing, indexing, and interpretation of database queries and results.
*   **Distributed State Management:** Core subsystems (`core_dispatcher`, `reachability_subsystem`) for maintaining consistent and accessible distributed state.
*   **Asynchronous Processing:** Utilizes asynchronous reducers (`async_reducer`) to handle complex concurrent operations efficiently.
*   **Operational Metadata Handling:** Tools for processing specialized metrics, data metadata, and configuration related to distributed systems and time series data.
*   **Security and Integrity:** Utilities for verifying data integrity and applying registration locks for safe concurrent operations.
*   **Network I/O:** Robust client handling, including rate-limited network interactions.

## 🏛️ Architecture Overview

The system is built around core components responsible for dispatching tasks, managing state, and handling intricate data operations. Key components include:

*   **Core Dispatcher (`src/core/core_dispatcher.rs`):** The central module orchestrating the flow and execution of services.
*   **State Subsystem (`src/core/reachability_subsystem.rs`):** Manages the distributed state and reachability logic.
*   **Database Interface (`src/db/sql_parser.rs`, `src/db/pgwire_parser.rs`):** Components focused on mapping system data through custom parsing and querying logic.
*   **Time Series Processing (`src/timeseries_materialize_scan.rs`):** Module dedicated to managing complex operations related to historical data analysis.
*   **Server Backend (`src/server.rs`, `src/runner_main.rs`):** Defines the entry points for executing and serving the orchestration logic.
*   **Utility Modules:** Various utility functions (`commit_message`, `setup_logging`, `volume_expansion_guide`, etc.) handle essential system housekeeping, locking mechanisms, data extraction, and resource allocation.

## 🛠️ Setup and Installation

To set up the development environment and run the system, follow these steps.

### Prerequisites

*   Rust compiler (for building the service)
*   Docker and Docker Compose (for environment management)

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jimmyf121/SystemDispatcher.git
    cd SystemDispatcher
    ```

2.  **Build and Run using Docker Compose:**
    Configuration for environment management and service orchestration is defined in `docker_compose.json`.
    ```bash
    docker-compose up --build
    ```

3.  **Build the Binary (Release):**
    Custom build steps for the executable are handled by `build_rs.rs`.
    ```bash
    cargo build --release
    ```

## 📚 Usage Examples

### Dispatching Workflow

The operational flows for SystemDispatcher are executed via the main runner entry points, allowing external systems to kick off high-throughput tasks.

*   Execution starts from `src/runner_main.rs`.
*   Server management and I/O operations utilize the components defined in `src/server.rs` and `src/network/rate_limited_client.rs`.

### Database Operations

Query processing is orchestrated by utilizing specialized parsers:

*   Data structures and definitions are handled in `src/db/column.rs`.
*   Advanced query execution relies on the `sql_parser.rs` module.

## 🔬 Testing

The repository includes thorough test coverage for core functions, utility modules, and performance benchmarks.

*   **Unit and Integration Tests:** Checks executed in `tests/tokenizer_test.rs`, `tests/node_arena_test.rs`, and `tests/type_tests.rs`.
*   **Performance Benchmarks:** Detailed performance analysis of key operations located in `tests/hmac_verify_bench.rs`.
*   **Deployment Verification:** Tests ensuring system deployment correctness reside in `tests/deployment_controller_tests.rs`.

## 📄 File Structure Guide

*   **`src/`:** Contains all source code, categorized by core components (`core/`, `db/`, `utils/`, `network/`).
*   **`tests/`:** Houses all unit, integration, and benchmark tests.
*   **`architecture_overview.md`:** Detailed documentation explaining the system's design philosophy and module relationships.
*   **`docker_compose.json`:** Definitions for containerized service setup and environment variables.
*   **`.json` Files (e.g., `model_metrics.json`, `eeg_data_metadata.json`):** Static or dynamic system configuration and metadata used by the orchestrator.
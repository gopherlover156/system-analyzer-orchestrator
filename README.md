# system-analyzer-orchestrator

A framework designed for orchestrating complex workflows involving service updates, event handling, and detailed security and health analysis across remote systems.

This orchestrator provides the necessary tools to manage system states, execute remote commands securely, monitor health metrics, and perform deep security posture analysis on deployed infrastructure.

## Features

*   **Service Orchestration:** Manage and execute service updates using manifest definitions and remote execution capabilities (SSH/remote commands).
*   **Event Handling:** Implement robust mechanisms for handling incoming events and routing them through defined processing pipelines.
*   **System Discovery:** Identify and map remote system components and configurations.
*   **Security Analysis:** Perform detailed security audits, including checking for forbidden markers and analyzing session affinity policies.
*   **Health Monitoring:** Track the health status and replica counts of services, facilitating proactive system management.
*   **Advanced Analysis:** Integrate capabilities for detailed system analysis, including LLM-based reporting and data normalization.

## Setup

The repository is written in Go and relies on a structured set of modules to perform its functions.

### Prerequisites

*   Go language (version 1.18+)
*   Basic understanding of remote system interaction (SSH).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-repo/system-analyzer-orchestrator.git
    cd system-analyzer-orchestrator
    ```

2.  **Build the project:**
    ```bash
    go build .
    ```

3.  **Configuration:**
    The framework relies on configuration files (e.g., `config.go`) and manifest files (`manifest.go`) to define the targets, services, and analysis rules. Ensure your configuration specifies the necessary credentials and targets for remote operations.

## Usage

The framework is designed to be orchestrated through defined workflows that combine the analysis, update, and event handling modules.

### Core Workflow Example

1.  **Discovery:** Use the discovery module to map the current state of remote systems.
2.  **Analysis:** Run security and health checks (`podsec_analyzer.go`, `hpa_health.go`) against the discovered systems.
3.  **Orchestration:** Based on the analysis results, execute service updates (`update_service.go`) via remote SSH (`remote_ssh.go`) or other execution methods.
4.  **Event Handling:** Process system events using the event handler module (`event_handlers.go`).
5.  **Reporting:** Utilize the LLM request functionality (`llm_requests.go`) to generate comprehensive analysis reports based on collected data.

### Module Overview

*   **`remote_ssh.go` / `ptexec.go`**: Handles secure communication and remote command execution for service updates.
*   **`manifest.go`**: Defines the desired state and configuration of services to be updated.
*   **`podsec_analyzer.go` / `forbiddenmarkers_analyzer.go`**: Executes detailed security checks on remote targets.
*   **`hpa_health.go` / `replica_count_loop.go`**: Monitors system health and replica status.
*   **`event_handlers.go`**: Manages the flow of events triggered by system state changes.
*   **`discovery.go`**: Facilitates the initial identification and mapping of remote systems.
*   **`config.go` / `error_utils.go`**: Provides centralized configuration management and robust error handling.
# RobRun-Multi-Instance

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-db2777?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-1d4ed8?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-2563eb?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0284c7?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

## Overview

RobRun‑Multi‑Instance is a robust, extensible framework that enables developers and system administrators to launch and manage multiple independent instances of the **RobRun** automation engine on a single host. The project abstracts the complexities of process orchestration, resource isolation, and configuration handling, providing a clean, programmatic interface for scaling automation workloads without sacrificing stability or security.

Originally conceived to support large‑scale test suites, continuous‑integration pipelines, and distributed data‑processing jobs, RobRun‑Multi‑Instance delivers a consistent experience across Linux, macOS, and Windows environments. By leveraging native process management facilities and optional container‑based isolation, the repository offers a flexible foundation that can be integrated into existing DevOps toolchains, CI/CD systems, or custom orchestration scripts.

The repository follows modern best practices for open‑source software: clear documentation, comprehensive type‑checked source code, automated testing, and continuous integration. Contributions are welcome, and a detailed contribution guide is provided in the `CONTRIBUTING.md` file.

---

## Key Features

- **Multi‑Instance Management**
 - Spawn, monitor, and terminate any number of RobRun workers simultaneously.
 - Automatic assignment of unique identifiers, ports, and temporary directories to avoid collisions.

- **Resource Isolation Options**
 - Native OS process isolation with configurable CPU and memory limits.
 - Optional Docker‑based sandboxing for environments that require stricter separation.

- **Dynamic Configuration Generation**
 - Templating engine creates per‑instance configuration files from a single master template.
 - Supports JSON, YAML, and TOML formats, with environment‑variable substitution.

- **Health‑Checking & Auto‑Recovery**
 - Periodic health probes detect hung or crashed instances.
 - Configurable restart policies (e.g., always, on‑failure, never).

- **Extensible Plugin System**
 - Hook points for custom logging, metrics collection, and pre‑/post‑run actions.
 - Plugins can be written in Python, Go, or any language that can communicate via STDIN/STDOUT.

- **Cross‑Platform Compatibility**
 - Tested on Ubuntu 20.04+, macOS 12+, and Windows Server 2019+.
 - Uses `subprocess` (Python) and `exec.Command` (Go) abstractions to hide platform differences.

- **Comprehensive CLI & API**
 - Command‑line interface (`rrmi`) for quick manual control.
 - RESTful HTTP API (optional) for programmatic orchestration from external services.

- **Logging & Observability**
 - Centralized log aggregation with per‑instance tagging.
 - Export of Prometheus‑compatible metrics (instance count, CPU/memory usage, restart frequency).

- **Safety Features**
 - Graceful shutdown handling to ensure in‑flight tasks complete before termination.
 - Built‑in rate limiting to prevent accidental resource exhaustion.

---

## Configuration

RobRun‑Multi‑Instance relies on a hierarchical configuration model. The top‑level file (`config.yaml`) defines global defaults, while per‑instance overrides are generated automatically at runtime.

### 1. Global Configuration (`config.yaml`)

```yaml
# Global settings that apply to every instance unless overridden
global:
 # Path to the RobRun binary (absolute or relative to this repo)
 robrun_path: "./bin/robrun"
 # Default working directory for all instances
 work_dir: "/var/robrun"
 # Default log directory
 log_dir: "./logs"
 # Maximum number of concurrent instances (0 = unlimited)
 max_instances: 0
 # Resource limits (optional)
 resources:
    cpu: "2"          # number of CPU cores per instance
    memory: "2GiB"    # memory limit per instance
 # Isolation mode: "none", "cgroup", "docker"
 isolation: "cgroup"
 # Restart policy: "always", "on-failure", "never"
 restart_policy: "on-failure"
 # Health check interval (seconds)
 health_check_interval: 30
 # Metrics endpoint (optional)
 metrics:
    enabled: true
    bind_address: "0.0.0.0:9090"
```

### 2. Instance Template (`instance_template.yaml`)

The template is used to generate a concrete configuration for each spawned instance. Placeholders are wrapped in double braces (`{{ }}`) and are replaced at launch time.

```yaml
instance:
 id: "{{INSTANCE_ID}}"
 port: "{{PORT}}"
 temp_dir: "{{WORK_DIR}}/tmp/{{INSTANCE_ID}}"
 log_file: "{{LOG_DIR}}/instance_{{INSTANCE_ID}}.log"
 # Additional custom settings can be added here
 custom:
    mode: "production"
    retries: 3
```

### 3. Environment Variable Overrides

You may override any configuration key by exporting an environment variable with the prefix `RRMI_`. For example:

```bash
export RRMI_GLOBAL_MAX_INSTANCES=10
export RRMI_RESOURCES_CPU="4"
```

These variables are read at startup and take precedence over values defined in the YAML files.

### 4. Docker Isolation (Optional)

If `isolation: "docker"` is selected, a minimal Dockerfile (`Dockerfile.isolation`) is used to build the sandbox image. The configuration supports additional Docker options:

```yaml
docker:
 image_name: "robrun/isolation:latest"
 network: "host"
 volumes:
    - "/var/robrun:/var/robrun"
    - "./logs:/app/logs"
 env:
    - "ROBRUN_ENV=container"
```

All Docker‑related settings are passed directly to the `docker run` command, allowing you to fine‑tune security contexts, user IDs, and capabilities.

---

## Usage Steps

Below is a step‑by‑step guide to get a functional multi‑instance environment up and running. The examples assume you have a recent version of Python 3.9+ or Go 1.20+ installed, as well as Git.

### 1. Clone the Repository

```bash
git clone https://github.com/your‑org/RobRun-Multi-Instance.git
cd RobRun-Multi-Instance
```

### 2. Install Dependencies

#### Python (if you prefer the Python controller)

```bash
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

#### Go (if you prefer the Go controller)

```bash
go mod tidy
```

Both controllers are shipped, so you can choose the language you are most comfortable with.

### 3. Build the RobRun Binary

RobRun‑Multi‑Instance does **not** ship the RobRun executable; you must provide it yourself.

```bash
# Example for a Go‑based RobRun
git clone https://github.com/your‑org/RobRun.git
cd RobRun
go build -o ../bin/robrun ./cmd/robrun
cd ..
```

Ensure the binary is executable (`chmod +x bin/robrun` on Unix).

### 4. Prepare Configuration

Copy the sample configuration files and edit as needed:

```bash
cp config.sample.yaml config.yaml
cp instance_template.sample.yaml instance_template.yaml
```

Edit `config.yaml` to match your environment (paths, resource limits, etc.). The template file usually does not need changes unless you have custom per‑instance parameters.

### 5. Start the Management Service

#### Using the Python CLI

```bash
./rrmi.py start --config config.yaml
```

#### Using the Go CLI

```bash
go run ./cmd/rrmi/main.go start --config config.yaml
```

The service will read the configuration, launch the requested number of instances (default is 1), and expose the optional HTTP API on the address defined under `metrics.bind_address`.

### 6. Interact with Instances

- **List Running Instances**

  ```bash
 ./rrmi.py list
  ```

- **Scale Up**

  ```bash
 ./rrmi.py scale --count 5 # Adds instances until total = 5
  ```

- **Terminate a Specific Instance**

  ```bash
 ./rrmi.py stop --id 3
  ```

- **Query Health**

  ```bash
 curl http://localhost:9090/health
  ```

All commands provide human‑readable output and return appropriate exit codes for scripting.

### 7. Stop the Service

When you are finished, shut down gracefully:

```bash
./rrmi.py shutdown
```

The manager will send termination signals to all child processes, wait for them to finish their current tasks, and then exit.

### 8. (Optional) Run as a System Service

For production deployments, you may want to run RobRun‑Multi‑Instance as a systemd service (Linux) or as a Windows Service. Example systemd unit file (`/etc/systemd/system/robrun-multi-instance.service`):

```ini
[Unit]
Description=RobRun Multi‑Instance Manager
After=network.target

[Service]
Type=simple
User=robrun
WorkingDirectory=/opt/RobRun-Multi-Instance
ExecStart=/opt/RobRun-Multi-Instance/.venv/bin/python /opt/RobRun-Multi-Instance/rrmi.py start --config /opt/RobRun-Multi-Instance/config.yaml
Restart=on-failure
Environment=RRMI_GLOBAL_MAX_INSTANCES=20

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable robrun-multi-instance
sudo systemctl start robrun-multi-instance
```

---

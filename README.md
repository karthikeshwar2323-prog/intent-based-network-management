# Intent-Based Network Management System (NMS)

## Overview

The Intent-Based Network Management System is a Python-based network automation solution designed to simplify and automate campus LAN management using high-level network intents.

The system allows administrators to define network requirements using YAML configuration files. These intents are processed, validated, and translated into supported network device configurations using NETCONF.

It also provides role-based policy management, conflict detection, configuration verification, drift detection, audit logging, monitoring metrics, and a Streamlit dashboard.

## Key Features

- YAML-based network intent definition and processing.
- Automated intent validation.
- Role-based network policy management.
- Teacher, student, and guest access policy modelling.
- Network policy conflict detection.
- Cisco IOS-XE XML configuration generation.
- NETCONF-based network device communication.
- Configuration backup and verification.
- Network configuration drift detection.
- JSON-based audit logging.
- Prometheus monitoring metrics.
- Streamlit-based management dashboard.

## System Architecture

```text
Administrator
     |
     v
YAML Intent Configuration
     |
     v
Intent Parser and Validator
     |
     v
Role-Based Policy Engine
     |
     v
Policy Conflict Detection
     |
     v
Configuration Generator
     |
     v
Configuration Backup
     |
     v
NETCONF
     |
     v
Cisco IOS-XE Device
     |
     v
Verification and Drift Detection
     |
     v
Audit Logs and Monitoring
     |
     v
Streamlit Dashboard
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| YAML | Intent definition |
| XML | Device configuration |
| YANG | Network data modelling |
| NETCONF | Network automation |
| Cisco IOS-XE | Network device platform |
| ncclient | NETCONF communication |
| Streamlit | Web dashboard |
| Prometheus | Monitoring |
| JSON | Audit logging |
| Ubuntu | Development environment |
| Git and GitHub | Version control |

## Project Modules

- **Intent Parser:** Reads and processes YAML-based network intents.
- **Validator:** Validates intent parameters.
- **Role Manager:** Assigns network roles.
- **Policy Engine:** Evaluates role-based network policies.
- **Conflict Detector:** Identifies contradictory policies.
- **ACL Generator:** Generates ACL-style policy representations.
- **Configuration Generator:** Creates supported Cisco XML configurations.
- **NETCONF Manager:** Establishes communication with network devices.
- **Backup Manager:** Saves existing device configurations.
- **Configuration Verifier:** Checks deployed configurations.
- **Drift Detector:** Identifies configuration differences.
- **Audit Logger:** Records system events.
- **Monitoring:** Exposes Prometheus metrics.
- **Dashboard:** Displays project information through Streamlit.

## Installation

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate to the project directory:

```bash
cd intent-network-management
```

Create a virtual environment:

```bash
python3 -m venv --system-site-packages venv
```

Activate it:

```bash
source venv/bin/activate
```

Configure the Python path:

```bash
export PYTHONPATH="$PWD/src:$PYTHONPATH"
```

Install the dependencies required by the project.

## Running the Project

### Run the Main Application

```bash
python main.py
```

Follow the application prompts to select the execution mode.

### Run the Streamlit Dashboard

```bash
streamlit run frontend/app.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

### Run the Monitoring Server

```bash
python src/observability/server.py
```

Metrics endpoint:

```text
http://localhost:8000/metrics
```

## Demonstrated Results

- Successful processing of YAML-based network intents.
- Role-based policy evaluation.
- Policy conflict detection.
- Cisco XML configuration generation.
- NETCONF connectivity with a Cisco IOS-XE sandbox.
- Successful interface configuration deployment.
- Configuration verification.
- Configuration backup.
- Drift detection.
- Audit logging and monitoring metrics.

**Example verification output:**

```text
Interface: GigabitEthernet2
Description: Campus Role-Based Network
Verification: PASSED
```

## Limitations

- Live deployment was demonstrated on a Cisco IOS-XE sandbox device.
- Live configuration was demonstrated for supported interface configuration.
- VLAN policies are modelled but were not successfully provisioned on the device.
- ACL-style policies are generated but not enforced as live device ACLs.
- Example identities are used instead of real campus authentication.
- Drift detection reports differences without automatic remediation.
- Multi-device orchestration is not implemented.

## Future Enhancements

- Live VLAN provisioning.
- ACL deployment and enforcement.
- Integration with RADIUS and 802.1X.
- Multi-device and multi-vendor automation.
- Automated drift remediation.
- Advanced network monitoring and analytics.
- Secure administrator authentication.
- Approval-based configuration deployment and rollback.

## Project Documentation

The `Project-Report-and-Demo-Video` folder contains:

- Final project report.
- Project demonstration video.

## Conclusion

The Intent-Based Network Management System demonstrates how high-level network requirements can be translated into supported network configurations through automation.

By integrating intent processing, policy management, NETCONF communication, configuration verification, monitoring, and visualization, the project provides a foundation for simplified and efficient campus LAN management.

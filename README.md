# BeaconChain: Disaster Family Reunification System

BeaconChain is a comprehensive disaster family reunification system built on the Algorand blockchain. It is designed to replace slow, paper-based victim identification processes with a high-speed, automated workflow that enables instant victim identification and family notification in under 3 seconds.

## Project Overview

-   **Goal**: To significantly reduce the time it takes to identify disaster victims and notify their families, leveraging the speed, security, and reliability of the Algorand blockchain.
-   **Problem**: Traditional family reunification systems are often slow, unreliable, and fail during emergencies. BeaconChain addresses this by providing a decentralized, resilient, and efficient solution.
-   **Blockchain**: Algorand MainNet, chosen for its Pure Proof-of-Stake consensus, instant finality, low transaction costs, and high uptime.

## System Architecture

```mermaid
graph TD
    subgraph Frontend DApp (React)
        A[Registration Form] --> B{Backend API};
        C[QR Scanner] --> B;
        D[Family Search] --> B;
        E[Admin Dashboard] --> B;
    end

    subgraph Backend API (Python)
        B --> F{Smart Contracts};
        B --> G[IPFS];
        B --> H[Notification Gateway];
    end

    subgraph Algorand Blockchain
        F --> I[VictimRegistration Contract];
        F --> J[EmergencyResponse Contract];
        F --> K[FamilyMatching Contract];
        I --> L[ASA (Victim ID)];
        I --> M[Box Storage (Profile)];
        J --> M;
        K --> M;
    end

    style Frontend DApp fill:#cde4ff
    style Backend API fill:#d5e8d4
    style Algorand Blockchain fill:#f8cecc
```

## Workflows

### Registration Workflow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant IPFS
    participant Algorand

    User->>Frontend: Fills out registration form
    Frontend->>Backend: Submits victim data and photos
    Backend->>IPFS: Stores encrypted photos
    IPFS-->>Backend: Returns photo hashes
    Backend->>Algorand: Calls VictimRegistration contract
    Algorand->>Algorand: Creates unique ASA (Victim ID)
    Algorand->>Algorand: Stores profile in Box Storage
    Algorand-->>Backend: Returns Victim ID
    Backend-->>Frontend: Confirms registration
    Frontend-->>User: Displays Victim ID and QR code
```

### Emergency Scan Workflow

```mermaid
sequenceDiagram
    participant Responder
    participant Frontend
    participant Backend
    participant Algorand
    participant NotificationGateway

    Responder->>Frontend: Scans victim's QR code
    Frontend->>Backend: Sends encrypted QR data
    Backend->>Backend: Decrypts QR to get Victim ID
    Backend->>Algorand: Calls EmergencyResponse contract
    Algorand-->>Backend: Returns victim profile
    Backend-->>Frontend: Displays victim profile
    Frontend-->>Responder: Shows victim information
    
    par
        Backend->>Algorand: Calls FamilyMatching contract
        Algorand-->>Backend: Confirms notification log
    and
        Backend->>NotificationGateway: Sends notification
        NotificationGateway-->>User: Delivers SMS/email
    end
```

## Key Features

-   **Pre-Disaster Registration**: Families can register their members before a disaster strikes, creating a secure digital profile.
-   **Instant Victim Identification**: Emergency responders can scan a QR code to instantly identify a victim and access their critical information.
-   **Automated Family Notification**: The system automatically notifies the victim's emergency contacts upon a successful scan.
-   **Secure Data Storage**: Victim profiles are stored securely on-chain using Algorand's Box Storage, with photos and documents stored on IPFS.
-   **Triple-Layer Encryption**: Data is protected with field-level, profile-level, and storage-level encryption.
-   **Real-Time Monitoring**: An admin dashboard provides real-time insights into system performance, network health, and SLA compliance.
-   **Offline Capability**: The QR code scanner is designed to work offline, storing scans and syncing them later when a connection is available.

## Technology Stack

-   **Blockchain**: Algorand MainNet
-   **Smart Contracts**: Python with the Puya Compiler
-   **Backend**: Python with the Algorand Python SDK
-   **Frontend**: React (TypeScript) with the Algorand TypeScript SDK
-   **Development Framework**: AlgoKit
-   **Distributed Storage**: IPFS

## Project Structure

```
beaconchain/
├── contracts/            # Smart contracts (Puya)
├── backend/              # Backend API (Python)
├── frontend/             # Frontend DApp (React)
├── tests/                # Unit, integration, and performance tests
└── scripts/              # Deployment, monitoring, and simulation scripts
```

## Getting Started

### Prerequisites

-   Python 3.10+
-   Node.js 16+
-   Docker Desktop (or another container engine)
-   AlgoKit CLI

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd beaconchain
    ```

2.  **Install Python dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Install frontend dependencies:**
    ```bash
    cd frontend
    npm install
    ```

### Running the Local Network

To develop and test the application, you need to run a local Algorand network using AlgoKit:

```bash
algokit localnet start
```

### Deployment

The smart contracts can be deployed to LocalNet, TestNet, or MainNet using the deployment script:

```bash
./scripts/deploy.sh localnet
```

### Running the Application

1.  **Start the backend server:**
    ```bash
    # (Instructions to run the backend server, e.g., using Flask or FastAPI)
    ```

2.  **Start the frontend DApp:**
    ```bash
    cd frontend
    npm start
    ```

### Running Tests

To run the test suite, use `pytest`:

```bash
pytest
```

## Usage

-   **Registration**: Access the web application to register family members and generate their unique QR codes.
-   **Scanning**: Emergency responders can use the scanner feature in the web app to scan a victim's QR code.
-   **Family Search**: Families can use the search portal to check the status of their loved ones.
-   **Dashboard**: Administrators can monitor the system's health and performance through the admin dashboard.

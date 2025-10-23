# Getting Started

This section guides you through installing, configuring, and running **openVRE** for the first time.  
You can deploy openVRE either manually from source or through a containerized (Docker-based) setup.

---

## 2.1 Installation Guide

openVRE provides a **central manager** and **user interface** for your local compute infrastructure.  
Several additional components (see the [Core Components](Overview#14-core-components)) are required to build a fully operational VRE deployment.

### 🐋 Docker-Based Architecture

The [Dockerized branch](https://github.com/inab/openVRE/tree/dockerized) of the main repository includes a **containerized version of openVRE** along with all essential services needed to deploy a minimal yet functional computational infrastructure.

While the underlying architecture remains identical to a manual installation, this version packages all components into Docker containers for **ease of deployment, portability, and scalability**.

![docker-architecture](https://github.com/inab/openVRE/raw/master/public/assets/layouts/layout/img/wiki/architecture_docker.png)

#### Why Docker?

- Simplifies the setup process — no manual dependency management  
- Ensures reproducibility across environments  
- Facilitates updates and scaling through `docker-compose`  
- Allows local testing before moving to production infrastructure  

---

### 🧰 Manual Installation

For environments where containerization is not possible, you can follow the **manual installation guide** provided in the main repository:

📄 [Step-by-step installation instructions](https://github.com/inab/openVRE/tree/master/install)  
📦 [openVRE source code repository](https://github.com/inab/openVRE)

This guide details how to:
- Build the PHP-based web service  
- Configure backend connections (databases, queues, authentication services)  
- Start and verify the platform components manually  

---

### 🚀 Docker-Based Deployment (Recommended)

To simplify setup, an out-of-the-box containerized deployment is available.  
This includes the openVRE core service and all **minimal dependencies** — authentication, local SGE queue, MongoDB, and other components required for an operational VRE.

| Deployment Method | Documentation |
|--------------------|---------------|
| **Containerized (Recommended)** | [Install.md](https://github.com/inab/openVRE-core-dev/blob/techton2025/Install.md) |

Example quick start:
```bash
# Clone the Dockerized branch
git clone -b dockerized https://github.com/inab/openVRE.git
cd openVRE

# Build and start containers
docker compose build
docker compose up -d

# Access the interface
open http://localhost:8080

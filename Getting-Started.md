# Getting Started

> This section guides you through installing, configuring, and running **openVRE** for the first time.  
> You can deploy openVRE in a containerized (Docker-based) setup, via the [Production Tutorial](Getting-started#production-tutorial), or for a quicker version, the [Development Tutorial](Getting-started#development-tutorial).

## 2.1 Installation Guide

openVRE provides a **central manager** and **user interface** for your local compute infrastructure.  
Several additional components (see the [Core Components](Overview#14-core-components)) are required to build a fully operational VRE deployment.

### 🐋 Docker-Based Architecture

The [openVRE main branch](https://github.com/inab/openVRE/tree/main) provides the **standard, containerized version of openVRE**, including all essential services required to deploy a fully functional computational infrastructure.

While the underlying architecture remains identical to a manual installation (https://github.com/inab/openVRE/tree/legacy), this version packages all components into Docker containers for **ease of deployment, portability, and scalability**.

![docker-architecture](https://github.com/inab/openVRE/raw/master/public/assets/layouts/layout/img/wiki/architecture_docker.png)

#### Why Docker?

- Simplifies the setup process — no manual dependency management  
- Ensures reproducibility across environments  
- Facilitates updates and scaling through `docker-compose`  
- Allows local testing before moving to production infrastructure  


## 2.2 Production Tutorial
<a name="production-tutorial"></a>
Step-by-step instructions to deploy openVRE in a production environment, including scaling and monitoring best practices.


## 2.3 Development Tutorial
<a name="development-tutorial"></a>

For quick local setup and testing, you can deploy an out-of-the-box, containerized openVRE instance.  
This includes the openVRE core service and all **minimal dependencies** — authentication, local SGE queue, MongoDB, and other essential components.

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
```
--- 

### Manual Installation - _(Deprecated)_

For environments where containerization is not possible, you can follow the **manual installation guide** provided in the main repository:

📄 [Step-by-step installation instructions](https://github.com/inab/openVRE/tree/legacy/install)  
📦 [openVRE source code repository](https://github.com/inab/openVRE/tree/legacy)

This guide details how to:
- Build the PHP-based web service  
- Configure backend connections (databases, queues, authentication services)  
- Start and verify the platform components manually  


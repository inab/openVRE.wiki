> This section guides you through installing, configuring, and running **dockerized openVRE** for the first time.  
> You can deploy openVRE via the [Production Tutorial](#production-tutorial) or for quick local testing via the [Development Tutorial](#development-tutorial).

## 2.1 Installation Guide

openVRE provides a **central manager** and **user interface** for your local compute infrastructure.  
Several additional components (see the [Core Components](Overview#14-core-components)) are required to build a fully operational VRE deployment.

### 🐋 Docker-Based Architecture

The [openVRE main branch](https://github.com/inab/openVRE/tree/main) provides the **standard, containerized version of openVRE**, including all essential services required to deploy a fully functional computational infrastructure.

While the underlying architecture remains identical to a manual installation ([legacy branch](https://github.com/inab/openVRE/tree/legacy)), this version packages all components into Docker containers for **ease of deployment, portability, and scalability**.

![docker-architecture](https://github.com/inab/openVRE/raw/master/public/assets/layouts/layout/img/wiki/architecture_docker.png)


## 2.2 Production Tutorial
<a name="production-tutorial"></a>

For a full-scale production deployment of openVRE, follow these steps:  
- Deploy to on-premises or cloud-based infrastructure with proper certifications
- Configure Authentication, Hashicorp Vault, MongoDB database for the production enviroment
- Use manual installation if customization of components and/or domains is needed 

| Deployment Method | Documentation |
|--------------------|---------------|
| **Containerized** | [Install.md](https://github.com/inab/openVRE/tree/main/Install.md) |

## 2.3 Development Tutorial
<a name="development-tutorial"></a>

For quick local setup and testing, you can deploy an *out-of-the-box containerized openVRE instance**.  
This includes the openVRE core service and all **minimal dependencies** — authentication, local SGE queue, MongoDB, and other components required for an operational VRE.


| Deployment Method | Documentation |
|--------------------|---------------|
| **Containerized (Recommended)** | [Install.md](https://github.com/inab/openVRE-core-dev/blob/master/Install.md) |

Example quick start:
```bash
# Clone the Dockerized branch
git clone  https://github.com/inab/openVRE-core-dev.git
cd openVRE-core-dev

# Build and start containers
docker compose up -d

# Access the interface
open http://localhost:8088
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

<p align="center">
⬅️ <a href="Overview">Previous: Overview</a> | <a href="Using-openvre">Next: Using OpenVRE </a> ➡️
</p>
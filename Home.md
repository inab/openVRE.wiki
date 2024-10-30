
![openvre](https://github.com/inab/openVRE/raw/d7999148241a410065a8aeb8334dbc175b5c0bcf/public/assets/layouts/layout/img/VRE_blue.png)

#### Table of contents

* [What is openVRE](#What-is-openVRE)
* [Architecture](#Architecture)
* [Installation](#Installation)
* [Components](#Components)
* [Puggable resources](#Puggable-resources)
* [Tools](#Tools)
* [Visualizers](#Visualizers)
* [Repository Interfaces](#Repository-Interfaces)

### What is openVRE

openVRE (open Virtual Research Environment) is an open-source platform specifically designed to facilitate the creation, management, and customization of **Virtual Research Environments (VREs)**. It provides the tools, frameworks, and the necessary compute infrastructure to rapidly build a **cloud-based working environment**. It offers:

![homepage](https://github.com/inab/openVRE/blob/master/public/assets/layouts/layout/img/wiki/mugvre_screenshot.png)

##### Key Features
- **Customizable front-end design**: openVRE offers a modular architecture that allows institutions or research groups to build **tailored VREs** that meet their specific research needs. Users can add or remove tools, customize the interface, and adapt the environment to different research workflows.

- **Data Management and Integration**: openVRE is designed to handle complex data management, supporting diverse data types and formats. It integrates data storage and metadata handling, making it easier for researchers to upload, import, organize, and manage their datasets.

- **Integrated Analytical and Computational Tools**: openVRE enables the modular integration of virtually any analytical tool. It handles the execution on a local cloud-based compute back-end or can also connect to high-performance computing (HPC) resources and cloud services to support computationally intensive tasks.

- **Interoperability with External Resources**: Designed with interoperability in mind, openVRE can link to external databases, repositories, and other research resources. This helps researchers streamline their workflow by bringing external data and resources into their VRE.

- **Data Sharing and Publication Support**: openVRE makes it easy to publish and share research data and results. Researchers can use openVRE to push their private datasets to long-term associated repositories like B2SHARE.

##### Benefits of openVRE
- Scalability and Flexibility: Institutions can deploy openVRE for projects of various sizes and can scale resources up or down based on project needs.
- Cost-Effectiveness: Being open-source, openVRE reduces costs associated with proprietary VREs.
- Enhanced Collaboration: With built-in collaborative tools, openVRE encourages knowledge sharing and teamwork, regardless of team location.
- Improved Data Governance: openVRE’s data management tools support quality control, versioning, and reproducibility, crucial for modern research.

### Architecture

The [main repository](https://github.com/inab/openVRE) contains the source code of openVRE, including a customizable web front-end and core code that manages data, metadata, processing units (analysis and visualization tools),  and computational resources. The following diagram illustrates a possible layout for a computational infrastructure based on openVRE:



![arch_1](https://github.com/inab/openVRE/raw/master/public/assets/layouts/layout/img/wiki/arch_openVRE_2.png)

Different components work together to provide a computational environment for analysis or visualization tools initiated by users via the VRE web interface. User requests are processed by the different scheduling systems supported. These launchers trigger in batch mode the tools within the local or remote compute back-end, either as software containers (i.e. Docker, Singularity) or as entire virtual machines (VMs). When VMs are enacted, resources are dynamically allocated on elastic virtual clusters horizontally scaling according to job requirements. As such, the analysis Tool being triggered is encapsulated on a transient and isolated computational environment, but with access to user's data volumes.

Once a job request reaches the allocated VM, tool execution begins. The integrated VRE tools are independent software components developed by third parties (e.g., bioinformaticians, researchers, statisticians) and are deployed on the on-premises VMs of the compute platform. All tools adhere to the common structure defined by the [openvre-tool-api](https://github.com/inab/openvre-tool-api), allowing the openVRE core to trigger them uniformly.

### Components
- **Virtual Research Environment**: Digital workspace designed to support the entire lifecycle of a research project. It provides researchers with the tools, services, and resources needed to conduct collaborative research online.
- *Job Schedulers*:
    - **Queue systems:**  openVRE relays on well-known workload managers to handle job scheduling and resource allocation. By default, support is given for SGE (Oracle Grid Engine, formerly Sun Grid Engine) and SLURM (Simple Linux Utility for Resource Management). They serve as the core server responsible for launching and managing jobs in a virtual cluster-based infrastructure. In this context, the openVRE core acts as a submitter node, dispatching jobs to VMs that host the tool code (the workers). Each tool has a dedicated queue, with several VM replicas associated with each queue. The availability of these replicas is managed by Oneflow, an OpenNebula service that dynamically provisions VMs based on configurable system metrics, such as VM load. Consequently, the number of queue workers can automatically adjust to meet demand, ensuring that there is always a VM available to handle job requests.
    - **PMES (Programming Model Enactment Service):** This service remotely controls job execution on the SGE core server in the underlying cloud platform via the Open Cloud Computing Interface (OCCI), independent of the cloud middleware used (e.g., OpenNebula, OpenStack). PMES oversees VM creation, contextualization, application execution, and VM termination, facilitating the efficient execution of jobs submitted to the SGE.

- **Tools Database (MongoDB):** The backbone of the openVRE architecture, MongoDB is a NoSQL database that stores all data, including user information, job metadata, and tool configurations. Its flexible schema allows for dynamic data modeling, making it ideal for the varying requirements of computational tasks. MongoDB ensures efficient data retrieval and management, supporting the scalability needed for large-scale analyses and visualizations.

 - **Authentication and Authorization Server (Keycloak):** Keycloak serves as the authorization and authentication component for openVRE. It can be installed locally or configured to refer to a remote domain. Keycloak enables secure user authentication and role-based access control, ensuring that only authorized users can access specific functionalities and data within the openVRE environment.
 - **Credentials Vault (HashiCorp):** HashiCorp Vault is used to securely store keys and credentials that users need to launch jobs or access computational environments and databases. Vault provides a robust security model for managing sensitive data, enabling dynamic secrets, and controlling access to various resources.

- **Analysis Tools (openvre-tool-api based):** analysis tools or workflows should present to a particular skeleton to ensure interoperability with openVRE backend. This is given by the openvre-tool-api, a set of parsing and modeling python classes that facilitate batch and asynchronous execution. It provides a common command-line client for openVRE tools, acting as an adapter and uniform entry point between the openVRE core and the application code.


##### Docker-based architecture

The [branch Dockerized](https://github.com/inab/openVRE/tree/dockerized) of the main repository provides a containerized version of openVRE along with the essential components needed to deploy a minimal yet functional computational cloud infrastructure.. While the underlying components for the infrastructure remain the same, they are packaged in a Docker environment for ease of deployment and scalability. The following diagram outlines these components:

![arch_2](https://github.com/inab/openVRE/raw/master/public/assets/layouts/layout/img/wiki/architecture_docker.png)

### Installation

openVRE provides a central manager and a user interface to the _in-premisses_ compute platform. Other components (see [the following section](#Components) ) are also required to build an operational infrastructure.  

#### Manual installation
Use the step-by-step [installation guide](https://github.com/inab/openVRE/tree/master/install) from the [OpenVRE source code](https://github.com/inab/openVRE) repository. It provide instructions on how to build and start the PHP-based application service.

#### Docker-based deployment
To simplify the installation process, the following repository contains the code for deploying an operational openVRE-based computational platform out of the box. It includes a composition of the minimal dependent [components](#Components) (_i.e._ an authentication service, a local SGE queue system, etc.) along with the openVRE service. 

| Containerized Deployment | [Install.md](https://github.com/inab/dockerized_vre/blob/hpc_access/Install.md) |
|-------------------------|--------------------------------------------------------|

### Pluggable resources 

openVRE supports three distinct types of pluggable software components that can be integrated into a functional VRE in a modular fashion by a VRE administrator. Depending on the implementation method, different tutorials and guidelines are available for integrating these resources.

### Tools
This installation guide provides instructions for implementing tools in openVRE. Depending on your preference and requirements, you can choose between two different methods: **Manual Installation** and **Dockerized Deployment**. Below are the details for each approach.
You can find the ste-by-step instruction on how to integrate a tool on the platform [here](https://github.com/inab/openVRE/wiki/Bring-your-own-tool) and [here](https://github.com/inab/openVRE/wiki/Bring-your-own-tool-dockerized) for Dockerized version.

##### Visualizers

##### Repository Interfaces


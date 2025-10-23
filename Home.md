
![openvre](https://github.com/inab/openVRE/raw/d7999148241a410065a8aeb8334dbc175b5c0bcf/public/assets/layouts/layout/img/VRE_blue.png)
# openVRE Documentation

>**openVRE** provides a modular, extensible Virtual Research Environment framework for integrating tools, workflows, and data repositories within collaborative scientific infrastructures._

## Table of Contents
### [Overview](Overview)
1.1 [What is openVRE](Overview#what-is-openvre)  
1.2 [Key Features](Overview#key-features)  
1.3 [Architecture](Overview#architecture)  
1.4 [Core Components](Overview#core-components)  
1.5 [Supported Technologies](Overview#supported-technologies)

### [Getting Started](Getting-Started)
2.1 [Installation Guide](Getting-Started#installation-guide)  
2.2 [Configuration](Getting-Started#configuration)  
2.3 [Quick Start](Getting-Started#quick-start)

### [Using openVRE](Using-openVRE)
3.1 [User Interface Overview](Using-openVRE#user-interface-overview)  
3.2 [Running Tools and Workflows](Using-openVRE#running-tools-and-workflows)  
3.3 [Data and Repository Management](Using-openVRE#data-and-repository-management)

### [Extending openVRE](Extending-openVRE)
4.1 [Bring Your Own Tool (BYOT)](byot)  
4.2 [Bring Your Own Tool — Dockerized](byot-dockerized)  
4.3 [Register a New Interactive Tool](register-interactive-tool)  
4.4 [Register a New Tool](register-tool)  
4.5 [Puggable Resources](Extending-openVRE#puggable-resources)  
4.6 [Visualizers](Extending-openVRE#visualizers)  
4.7 [Repository Interfaces](Extending-openVRE#repository-interfaces)

### [System Administration](Admin-Guide)
5.1 [User and Permissions Management](Admin-Guide#user-and-permissions-management)  
5.2 [Monitoring and Logs](Admin-Guide#monitoring-and-logs)  
5.3 [Updating and Maintenance](Admin-Guide#updating-and-maintenance)  
5.4 [Backup and Recovery](Admin-Guide#backup-and-recovery)

### [Developer Documentation](Developer-Guide)
6.1 [Development Environment Setup](Developer-Guide#development-environment-setup)  
6.2 [API Reference](Developer-Guide#api-reference)  
6.3 [Contributing Guidelines](Developer-Guide#contributing-guidelines)

### [Additional Resources](Additional-Resources)
7.1 [FAQ](Additional-Resources#faq)  
7.2 [Troubleshooting](Additional-Resources#troubleshooting)  
7.3 [Citation and Acknowledgements](Additional-Resources#citation-and-acknowledgements)  
7.4 [License](Additional-Resources#license)

---

## What is openVRE
openVRE is an open-source framework designed to create customizable Virtual Research Environments for data-driven research. It integrates computing, storage, and analytical tools in a unified web-based platform.

## Architecture
- Modular and microservice-based
- RESTful API backend
- Extensible tool and visualization plugin system
- Integration with containerized environments (e.g., Docker)

## Installation
Refer to the [Installation Guide](#installation) for detailed steps on setting up openVRE in your environment.


### Tools

##### What are openVRE Tools?

openVRE Tools are modular computational units in the openVRE analysis platform, enabling diverse research functions. Developed by third-party Tool Developers, these tools are parameterized by researchers to fit specific project needs. Once configured, they are scheduled and executed by the platform’s compute back-end. Implemented within **software containers** (e.g., Docker, Singularity), openVRE Tools ensure compatibility, portability, and isolation, making it straightforward to integrate various analytical tools or pipelines seamlessly into the research platform.

![tool_parts](https://github.com/inab/openVRE/blob/master/public/assets/layouts/layout/img/wiki/tool_parts.png)


***

```
$TOOL_EXECUTABLE                      \
    --config job_configuration.json   \
    --in_metadata input_metadata.json \
    --out_metadata manifest_output.json > tool.log
```

***

##### Types of Tools

There are two primary categories of tools within the openVRE platform:

- **Non-Interactive Tools**: These operate in batch mode, processing data without user intervention, making them ideal for automated tasks and large datasets.

- **Interactive Tools**: These provide a user-friendly, web-based interface that allows researchers to engage directly with the tool, facilitating real-time data analysis and customization.


##### How to bring your own tool?

This installation guide provides instructions for implementing tools in openVRE. Depending on your preference and requirements, you can choose between two different methods: **Manual Installation** and **Dockerized Deployment**. Below are the details for each approach.
You can find the ste-by-step instruction on how to integrate a tool on the platform [here](https://github.com/inab/openVRE/wiki/Bring-your-own-tool) and [here](https://github.com/inab/openVRE/wiki/Bring-your-own-tool-dockerized) for Dockerized version.

### Repository Interfaces

Exist a collection of already implemented data repository interfaces ready to be integrated in any openVRE. Here the list

- OpenStack Swift Object Storage: Swift is an OpenStack service for scalable, distributed storage, commonly used for archiving large datasets in research and industry. It enables researchers to store, retrieve, and share unstructured data securely and efficiently across distributed systems.

- via WebDAV:
    - Nextcloud: Nextcloud is an open-source platform for file sharing and collaboration, allowing researchers to manage, sync, and securely share data through WebDAV support, which enables remote access and integration with other services.

- via HTTP APIs:
    - XNAT (eXtensible Neuroimaging Archive Toolkit) is an open-source imaging informatics platform for storing, managing, and sharing neuroimaging and biomedical research data, frequently used in medical imaging studies.

    - ArrayExpress: A functional genomics data repository managed by EMBL-EBI, ArrayExpress archives and provides access to gene expression data from high-throughput technologies, facilitating data reuse and integrative analysis.

    - BigNASim: BigNASim is a specialized repository and data management platform for nucleic acid simulations, offering structured data resources for large-scale bioinformatics and computational chemistry projects involving DNA and RNA structures.

- European Genome-Phenome Archive (EGA): The EGA provides secure data storage and controlled access for genomic and phenotypic data, supporting personalized medicine research by sharing sensitive human data responsibly within the European research community.

- B2SHARE: Developed by EUDAT, B2SHARE is an open data repository service for researchers to store, publish, and share research data while supporting metadata standards for findability and interoperability.

- Rclone (*in progress*): Rclone is a command-line tool designed for managing, syncing, and transferring data across various cloud storage services. It supports encrypted transfers and integrates with over 40 storage backends, making it popular in research environments that require secure data movement and replication across platforms.

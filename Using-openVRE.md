> This section guides you through installing, configuring, and running **dockerized openVRE** for the first time.  
> You can deploy openVRE via the [Production Tutorial](#production-tutorial) or for quick local testing via the [Development Tutorial](#development-tutorial).

## 2.1 Installation & Access
<a name="installation-access"></a>

openVRE provides a **central manager** and **user interface** for your local compute infrastructure.  
Several additional components (see the [Core Components](Overview#core-components)) are required to build a fully operational VRE deployment.

### 🐋 Docker-Based Architecture

The [openVRE main branch](https://github.com/inab/openVRE/tree/main) provides the **standard, containerized version of openVRE**, including all essential services required to deploy a fully functional computational infrastructure.

While the underlying architecture remains identical to a manual installation ([legacy branch](https://github.com/inab/openVRE/tree/legacy)), this version packages all components into Docker containers for **ease of deployment, portability, and scalability**.

<img width="921" height="645" alt="vre1" src="https://github.com/user-attachments/assets/99265051-f0fb-411e-9bf6-a5d37b45c74c" />


---

### 2.1.1 Installation Guide
<a name="installation-guide"></a>

The installation process involves setting up all required services, including the core web application, authentication, and resource management layers.

| Deployment Type | Repository / Documentation |
|------------------|-----------------------------|
| **Docker (Recommended)** | [Install.md – Main Branch](https://github.com/inab/openVRE/tree/main/Install.md) |
| **Manual (Legacy)** | [Install – Legacy Branch](https://github.com/inab/openVRE/tree/legacy/install) |


### 2.1.2 Production Tutorial
<a name="production-tutorial"></a>

For a **full-scale production deployment** of openVRE, follow these steps:

- Deploy to **on-premises or cloud-based infrastructure** with the necessary security certifications  
- Configure **Authentication**, **HashiCorp Vault**, and **MongoDB** for the production environment  
- Use **manual installation** if extensive customization of components or domains is required  

| Deployment Method | Documentation |
|--------------------|---------------|
| **Containerized (Production)** | [Install.md](https://github.com/inab/openVRE/tree/main/Install.md) |

### 2.1.3 Development Tutorial
<a name="development-tutorial"></a>

For quick local setup and testing, you can deploy an **out-of-the-box containerized openVRE instance**.  
This setup includes the openVRE core service and all **minimal dependencies** — authentication, local SGE queue, MongoDB, and other components needed for a self-contained test environment.

| Deployment Method | Documentation |
|--------------------|---------------|
| **Containerized (Recommended)** | [Install.md – Dev Branch](https://github.com/inab/openVRE-core-dev/blob/dev/Install.md) |

**Example Quick Start:**

```bash
# Clone the Dockerized development branch
git clone https://github.com/inab/openVRE-core-dev.git
cd openVRE-core-dev

# Build and start containers
docker compose up -d

# Access the interface
open http://localhost:8088
```


### Manual Installation - _(Deprecated)_

For environments where containerization is not possible, you can follow the **manual installation guide** provided in the main repository:

📄 [Step-by-step installation instructions](https://github.com/inab/openVRE/tree/legacy/install)  
📦 [openVRE source code repository](https://github.com/inab/openVRE/tree/legacy)

This guide details how to:
- Build the PHP-based web service  
- Configure backend connections (databases, queues, authentication services)  
- Start and verify the platform components manually. 


## 2.2 User Interface Overview
<a name="user-interface-overview"></a>

The main landing page presents a clean, intuitive user interface that foregrounds the core tools available within the platform.  
An organized navigation menu on the left guides users through different sections that correspond to key phases of the research lifecycle, promoting a logical and streamlined workflow.

<p align="center">
<img width="75%" alt="main-ui" src="https://github.com/user-attachments/assets/020b3ca8-1be3-4a56-9dc2-c85678b29c37" />
</p>

Users begin by authenticating through the **“Log In”** option located in the upper-right corner.  
After successful authentication, they access their **personal workspace** and profile session, which includes unique tokens for both identity and Vault-based secure access.

Within the profile, the **“Linked Accounts”** tab allows users to securely store credentials required for connecting to external computing resources or data repositories integrated within the platform.

<p align="center">
<img width="75%" alt="profile" src="https://github.com/user-attachments/assets/1c73c944-99af-48e2-bd61-808b1e542d20" />
<img width="75%" alt="linked-accounts" src="https://github.com/user-attachments/assets/58d19001-8f5d-4c37-bdae-66b9c8cab83b" />
</p>

Once logged in, users are redirected to their **personalized dashboard**, which displays project-specific data, available tools, and workflows.  
Navigation menus provide easy access to key sections such as **Data Management** and **Tool Execution**, either from workspace boxes or directly through the sidebar.


## 2.3 Data and Repository Management
<a name="data-and-repository-management"></a>

The **“Get Data”** section enables users to browse datasets, validate metadata, and upload or download files.  
Ensuring metadata compatibility is essential—data must be available and correctly formatted before job submission, as tools only process inputs matching their expected metadata and formats.

### 2.3.1 Working with External Data Repositories
<a name="working-with-external-data-repositories"></a>

Users can connect to and import data from external sources and repositories such as **EGA**, **euroBioImaging**, or **Molgenis**.

Integration with **OpenStack Object Storage (Swift)** provides:
- **Anonymous read-only**, **ACL-defined**, or **temporary** access  
- Storage hierarchy mirroring the container structure of the object storage  
- Secure token management through **Vault-based secrets** and **application credentials**

Data transfers are performed programmatically using `cURL` commands or the **OpenStack client** interface.

### 2.3.2 Uploading and Organizing Data
<a name="uploading-and-organizing-data"></a>

Users can import or upload data through multiple options:

- **Drag and drop** multiple files or create new text files within the workspace  
- **Import from URLs** or external repositories  
- **Maximum upload size per file:** 4 GB (configurable)  
- **Metadata** is required to ensure data traceability and compatibility  

<p align="center">
<img width="75%" alt="upload" src="https://github.com/user-attachments/assets/2490d67a-1296-43bd-98ae-698ae73f0667" />
</p>

Example datasets are also available for training and demonstration purposes, allowing users to test workflows without uploading personal data.

> **For developers:** See [Implement a New Data Interface](Add-your-own-data), [Register a New Linked Site](Add-new-linked-site), and [Set a New Linked Account](set-linked-account) for extending data integration capabilities.



## 2.4 Running Tools and Workflows
<a name="running-tools-and-workflows"></a>

In the **“Run Tool”** section, users can select analysis tools or workflows, view descriptions, and configure execution parameters.

<p align="center">
<img width="75%" alt="select-tool" src="https://github.com/user-attachments/assets/12168b4e-aabb-45ee-a62c-978dcbbcfb88" />
<img width="75%" alt="tool-config" src="https://github.com/user-attachments/assets/41be139b-58d4-436d-aed1-1d682656fdb7" />
</p>

Available tools can run across different execution environments, including **local servers**, **HPC clusters**, or **cloud platforms**, based on resource availability and user authorization.

### 2.4.1 Monitoring Executions
<a name="monitoring-executions"></a>

After job submission, openVRE provides real-time monitoring of the analysis.  
Users can view **status updates**, **queue information**, and **resource usage** directly from the workspace dashboard.

<p align="center">
<img width="75%" alt="monitor" src="https://github.com/user-attachments/assets/47746e2c-7618-4093-bbbe-5b5749faa50e" />
</p>

### 2.4.2 Viewing Results and Outputs
<a name="viewing-results-and-outputs"></a>

Upon completion, results are stored in the user’s workspace for persistent access.  
If the job was run in **anonymous mode**, results are **not persistent** and should be downloaded during the active session.

<p align="center">
<img width="75%" alt="results" src="https://github.com/user-attachments/assets/cab30520-a3b2-43cb-9883-d15611592708" />
</p>

> **For developers:** To integrate new tools, refer to [Bring Your Own Tool](Bring-your-own-tool-dockerized), [Register a New Tool](Register-new-tool), and [Register an Interactive Tool](Register-new-interactive-tool).


## 2.5 Visualization and Results
<a name="visualization-and-results"></a>

openVRE supports **built-in visualizers** to explore and interpret analysis outputs directly within the interface.

### 2.5.1 Visualizers
<a name="visualizers"></a>

Visualizers allow for interactive result exploration (e.g., genome browsers, 3D molecule viewers, or image analysis dashboards).  
They are dynamically registered and can be extended by developers through the [registration of an interactive tool](Register-new-interactive-tool) module.

### 2.5.2 Common Visualizer Examples
<a name="common-visualizer-examples"></a>

- **BioJS components** for sequence and protein structure visualization  
- **Plotly.js** dashboards for data analytics  
- **3Dmol.js** for molecular structure exploration  

<p align="center">
⬅️ <a href="Using-openvre">Previous: Using-openvre</a> | <a href="Developing-and-Administering-Openvre">Next: eveloping and Administering OpenVRE </a> ➡️
</p>
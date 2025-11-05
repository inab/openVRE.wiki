> This section guides you through installing, configuring, and running **dockerized openVRE** for the first time.  
> You can deploy openVRE via the [Production Tutorial](#production-tutorial) or for quick local testing via the [Development Tutorial](#development-tutorial).

## 2.1 Installation & Access
<a name="installation-access"></a>

openVRE provides a **central manager** and **user interface** for your local compute infrastructure.  
Several additional components (see the [Core Components](Overview#core-components)) are required to build a fully operational VRE deployment.

### 🐋 Docker-Based Architecture

The [openVRE main branch](https://github.com/inab/openVRE/tree/main) provides the **standard, containerized version of openVRE**, including all essential services required to deploy a fully functional computational infrastructure.

While the underlying architecture remains identical to a manual installation ([legacy branch](https://github.com/inab/openVRE/tree/legacy)), this version packages all components into Docker containers for **ease of deployment, portability, and scalability**.

![docker-architecture](https://github.com/inab/openVRE/raw/master/public/assets/layouts/layout/img/wiki/architecture_docker.png)

---

### 2.1.1 Installation Guide
<a name="installation-guide"></a>

The installation process involves setting up all required services, including the core web application, authentication, and resource management layers.

| Deployment Type | Repository / Documentation |
|------------------|-----------------------------|
| **Docker (Recommended)** | [Install.md – Main Branch](https://github.com/inab/openVRE/tree/main/Install.md) |
| **Manual (Legacy)** | [Install – Legacy Branch](https://github.com/inab/openVRE/tree/legacy/install) |

---

### 2.1.2 Production Tutorial
<a name="production-tutorial"></a>

For a **full-scale production deployment** of openVRE, follow these steps:

- Deploy to **on-premises or cloud-based infrastructure** with the necessary security certifications  
- Configure **Authentication**, **HashiCorp Vault**, and **MongoDB** for the production environment  
- Use **manual installation** if extensive customization of components or domains is required  

| Deployment Method | Documentation |
|--------------------|---------------|
| **Containerized (Production)** | [Install.md](https://github.com/inab/openVRE/tree/main/Install.md) |

---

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








> This section guides you through the **dockerized openVRE** platform front-end and its components, to enable extensive computational expertise for researchers and end-user s.   

## 3.1 User Interface Overview

The main landing page presents a clean and intuitive user interface that foregrounds the core tools available within the platform, visually centered for immediate access. On the left side, an organized navigation menu guides users through different sections that correspond to key phases of the biomedical research lifecycle, promoting a logical and streamlined workflow.

<p align="center">
<img  width="75%" alt="1" src="https://github.com/user-attachments/assets/020b3ca8-1be3-4a56-9dc2-c85678b29c37" />
</p>

Users begin their journey by authenticating themselves through the **“Log In”** option located in the upper-right corner of the homepage interface. Upon successful authentication, users access their personal profile session, where a unique token associated with their identity is associated, as well as one for their Vault access. Additionally, the profile includes a **“Linked Accounts”** tab, where users can securel

y save credentials required for computing resources or access to integrated databases within the platform.

<p align="center">
<img width="75%" alt="2" src="https://github.com/user-attachments/assets/1c73c944-99af-48e2-bd61-808b1e542d20" />
<img width="75%" alt="3" src="https://github.com/user-attachments/assets/58d19001-8f5d-4c37-bdae-66b9c8cab83b" />
</p>
Once logged in, users are redirected to their personalized workspace—a centralized dashboard displaying project-specific data, available tools, and workflows. Navigation menus provide straightforward access to critical sections such as data management and tool execution, which normally can be opened or directly from one of the boxes of the workspace, or otherwise on the left menu.

## 3.2 Data and Repository Management

Within the **“Get Data”** section, users can browse datasets from various data providers integrated into the system, view and validate associated metadata, and upload or download data files as needed. Metadata validation ensures that data compatibility and usage constraints align with selected tools, and users are prompted to adjust inconsistencies proactively. It is really important to retrieve or upload the necessary input data before starting the job submission, because for the input selection the data are gonna be filtered out following their metadata and compatible format for the tool, and are not going to be uploaded on the fly. 

Users can import or upload data into their workspace using three available options:

### 3.2.1 Upload Files
- Drag and drop multiple files directly into the upload area, or create new text files within the workspace.  
- Import data from external sources such as **URLs** or repositories (e.g. *EGA*).  
- Maximum upload size per file: **4 GB** (configurable).  
- Uploaded files must include **metadata** to ensure traceability and reference within the Analysis Platform.


### 3.2.2 From Catalogue
- Browse data catalogs integrated into the platform (e.g. *euroBioImaging*, *Molgenis*).  
- Access and import datasets directly from **OpenStack Object Storage (Swift)** through the web interface.  
- The storage hierarchy mirrors the container structure of the Object Storage, offering:  
  - **Anonymous read-only access**  
  - **ACL-defined access**  
  - **Temporary access**  
- Authentication and token management are handled via **Vault-based secrets** and **application credentials**.  
- File transfer from Object Storage is performed programmatically using `cURL` commands through the **OpenStack client**.


### 3.2.3 Import Example Dataset
- Load preconfigured **example datasets** for testing, demonstrations, or training purposes.  
- Provides quick access to ready-to-use data, allowing users to explore the Analysis Platform without uploading personal files.

<p align="center"><img width="75%" alt="5" src="https://github.com/user-attachments/assets/2490d67a-1296-43bd-98ae-698ae73f0667" /></p>


> For further development details, in admin mode, check the [Implement a New Data Interface](Add-your-own-data), [Register a New Linked Site](Add-new-linked-site) and [Set a New Linked Account](set-linked-account) to add and register properly to the platform new computational and data sites. 


## 3.3 Running Tools and Workflows

In the **“Run Tool”** section, users select appropriate analysis tools or workflows filtered by keywords or categories, accompanied by brief descriptions of their functions.  The user can select the tool from the main landing page, from the box visual representation system. In the image, the tool selected is the example tool SEQio for retrieval of specific FASTA sequence from a larger file.
<p align="center"><img width="75%" alt="8" src="https://github.com/user-attachments/assets/12168b4e-aabb-45ee-a62c-978dcbbcfb88" /></p>
<p align="center"><img width="75%" alt="9" src="https://github.com/user-attachments/assets/41be139b-58d4-436d-aed1-1d682656fdb7" /></p>

Upon selection, users configure tool-specific input parameters, computational settings, and output preferences. Crucially, users can also choose the execution environment—options include local machines, high-performance computing (HPC) clusters, or cloud platforms. The availability of tools within a given environment is dynamically enabled based on resource availability and authorization. 

<p align="center"><img width="75%" alt="10" src="https://github.com/user-attachments/assets/47746e2c-7618-4093-bbbe-5b5749faa50e" /></p>

After job submission, the platform returns users to their workspace, where real-time status updates and execution summaries provide ongoing monitoring and result access. These are going to be saved consistently on the User workspace, but if the analysis has been carried out in anonymous user mode, then the results are not persistent and should be consulted in that very session.

<p align="center"><img width="75%" alt="15" src="https://github.com/user-attachments/assets/cab30520-a3b2-43cb-9883-d15611592708" /></p>

> For further development details, in admin mode, check the [Bring your own tool](Bring-your-own-tool-dockerized) session, on how to conifgure and set up tools for the openVRE, and [register a new tool](Register-new-tool) and/or [register an interactive one](Register-new-interactive-tool), on how to register the tools properly to the platform.


<p align="center">
⬅️ <a href="Getting-Started">Previous: Getting Started</a> | <a href="Extending-openvre">Next: Extending OpenVRE </a> ➡️
</p>
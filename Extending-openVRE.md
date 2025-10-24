
## Tools

### 4.1 What Are openVRE Tools?

**openVRE Tools** are modular computational units within the openVRE analysis platform that enable diverse research workflows.  
Developed by third-party tool developers, these tools can be parameterized by researchers to suit specific project needs.  
Once configured, they are executed by the platform’s compute back end.

Each tool runs within a **software container** (e.g., Docker, Singularity), ensuring compatibility, portability, and isolation — making integration seamless and reproducible.

![tool_parts](https://github.com/inab/openVRE/blob/master/public/assets/layouts/layout/img/wiki/tool_parts.png)

```bash
$TOOL_EXECUTABLE                      \
    --config job_configuration.json   \
    --in_metadata input_metadata.json \
    --out_metadata manifest_output.json > tool.log 
```
### 4.1.1 Types of Tools

There are two main categories of tools in openVRE:

- **Non-Interactive Tools** — Operate in batch mode without user input. Ideal for large-scale or automated analyses.  
- **Interactive Tools** — Provide a web-based interface for real-time interaction and visualization of results.

### 4.1.2 How to Bring Your Own Tool

openVRE supports multiple methods for integrating your own tools:

- [**Bring Your Own Tool**](Bring-your-own-tool) — Manual integration of tools using the openVRE API and configuration templates.  
- [**Bring Your Own Tool — Dockerized**](Bring-your-own-tool-dockerized) — Container-based approach for portable and reproducible tool deployment.

Each guide provides step-by-step instructions for registration, configuration, and validation within the platform.


## 4.2 Repository Interfaces

openVRE provides pre-built **repository interfaces** that allow integration with popular research data storage and sharing services.  
These interfaces enable seamless transfer, management, and publication of data from within openVRE.

### 4.2.1 Supported Repository Interfaces

- **OpenStack Swift Object Storage** — Scalable, distributed storage service used for archiving large research datasets.

- **WebDAV-based Integrations:**
  - **Nextcloud** — Open-source file sharing and collaboration platform supporting WebDAV for secure access and synchronization.

- **HTTP API-based Integrations:**
  - **XNAT (eXtensible Neuroimaging Archive Toolkit)** — Biomedical and neuroimaging data management platform.
  - **ArrayExpress** — EMBL-EBI repository for gene expression and functional genomics datasets.
  - **BigNASim** — Repository for nucleic acid simulations and bioinformatics data involving DNA/RNA structures.

- **European Genome-Phenome Archive (EGA)** — Secure repository for sensitive genomic and phenotypic data, supporting controlled-access research.

- **B2SHARE** — EUDAT open data repository for storing, publishing, and sharing research data with metadata compliance.

- **Rclone** *(in progress)* — Command-line tool supporting 40+ cloud storage backends, ideal for syncing and secure data transfers.


## 4.3 Puggable Resources

openVRE supports **puggable resources**, which are modular connectors for extending access to external computational, data, or visualization services.  
Administrators can configure new back ends or link remote HPC/cloud systems, enabling hybrid or distributed computing environments.

### 4.3.1 Key Resource Types

- Compute resources (local clusters, cloud VMs, HPC systems)  
- Storage back ends (S3, Swift, WebDAV)  
- Visualization servers and dashboards  


## 4.4 Visualizers

**Visualizers** in openVRE provide graphical interfaces to explore, interpret, and present research results.  
They are integrated similarly to tools but focus on visualization outputs rather than computation.

### 4.4.1 Common Visualizer Examples

- Plotly/Dash or Bokeh apps for interactive plots  
- JupyterLab-based dashboards for exploratory analysis  
- Custom web visualizers integrated through the openVRE API  

Each visualizer is defined as a standalone service or container that reads the output data and metadata from analytical tools, ensuring reproducibility and interactive accessibility.


## 4.5 Related Topics

For further extensions and configuration details, see:

- [Register a New Tool](Register-new-tool)  
- [Register a New Interactive Tool](Register-new-interactive-tool)  
- [Implement a New Data Interface](Add-your-own-data)  
- [Register a New Linked Site](Add-new-linked-site)  
- [Set a New Linked Account](set-linked-account)
- [Graphic Configuration](graphic-configuration)
---

### ✅ Notes

- Each `##` corresponds to the numbering in your Wiki (`4.1`, `4.2`, etc.), matching the sidebar references.  
- All internal links (e.g., `Bring-your-own-tool`, `Register-new-tool`) align with your Wiki page titles.  
- Headings and anchors follow GitHub’s automatic anchor rules (for example, `## 4.2 Repository Interfaces` → `#42-repository-interfaces`).  
- Code and images render cleanly in GitHub’s Wiki viewer.
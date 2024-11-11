# Installing and Instantiating a Non-Interactive Tool in openVRE

This documentation outlines the process for adding a **non-interactive tool** to the openVRE platform. In this case, we will use the **SEQIO Tool** as an example. The SEQIO Tool processes a _FASTA file_ and extracts sequences based on a list of IDs provided in a separate text file, generating a new FASTA file with the selected sequences.

The tool is designed to be **dockerized and non-interactive**, meaning that the user provides the required input files (FASTA file and ID list file) and submits the job to the system. Once the job completes, the user can download the resulting FASTA file that contains the extracted sequences.

The installation process includes the following steps:

1. Setting up the tool directory.
2. Modifying input and output PHP files for proper configuration.
3. Updating asset paths and images for the tool interface.
4. Adding the tool configuration to the MongoDB database.
5. Ensuring consistency across file_type and data_type collections in MongoDB.


***
The working directory for this tutorial is the _dockerized_vre_ from the previous step of [installing the Dockerized version of VRE](https://github.com/inab/dockerized_vre/blob/hpc_access/Install.md) and [Creating a Dockerized VRE adapted tool](https://github.com/inab/openVRE/wiki/Bring-your-own-tool-dockerized).
***

## **Step 1: Set Up the Tool Directory**
1. **Navigate to the tools directory** in your openVRE system:
```
cd volumes/openVRE/tools/
```
2. 








































































## MongoDB JSON schema 

```
{
    "_id": "seqio_tool",
    "name": "SEQIO Tool",
    "title": "SEQIO Tool for FASTA Extraction",
    "short_description": "A tool for extracting sequences from FASTA files based on IDs.",
    "long_description": "SEQIO Tool is designed to extract specific sequences from a FASTA file using a list of IDs provided in a separate text file.",
    "url": "https://example.com/seqio_tool",
    "publication": "",
    "owner": {
      "author": "Maria Paola Ferri",
      "institution": "Barcelona Supercomputing Center",
      "contact": "maria.ferri@bsc.es",
      "url": ""
    },
    "status": {
      "$numberInt": "1"
    },
    "external": true,
    "keywords": [
      "fasta",
      "extraction",
      "sequence"
    ],
    "infrastructure": {
      "memory": {
        "$numberInt": "12"
      },
      "cpus": {
        "$numberInt": "4"
      },
      "executable": "/home/vre_template_tool/VRE_RUNNER",
      "container_image": "mapoferri/techton-seq-tool",
      "clouds": {
        "my_on_premises_cloud": {
          "launcher": "docker_SGE",
          "default_cloud": true,
          "queue": "local.q",
          "executable": "/home/vre_template_tool/VRE_RUNNER",
          "executable_type": "docker"
        }
      }
    },
    "input_files": [
      {
        "name": "input_fasta",
        "description": "Input FASTA file containing sequences.",
        "help": "Provide the FASTA file from which to extract sequences.",
        "file_type": [
          "FASTA"
        ],
        "data_type": [
          "sequence_data"
        ],
        "required": true,
        "allow_multiple": false
      },
      {
        "name": "ids_txt",
        "description": "Text file containing the IDs of sequences to extract.",
        "help": "Provide a text file with sequence IDs, one per line.",
        "file_type": [
          "TXT"
        ],
        "data_type": [
          "id_list"
        ],
        "required": true,
        "allow_multiple": false
      }
    ],
    "input_files_public_dir": [],
    "input_files_combinations": [],
    "arguments": [
      {
        "name": "min_length",
        "description": "Minimum length for sequences to be extracted.",
        "help": "Specify a number between 30 and 100.",
        "type": "integer",
        "min": 30,
        "max": 100
      }
    ],
    "has_custom_viewer": false,
    "output_files": [
      {
        "name": "output_fasta",
        "required": true,
        "allow_multiple": false,
        "file": {
          "file_type": "FASTA",
          "data_type": "extracted_sequences",
          "meta_data": {
            "visible": true,
            "description": "FASTA file containing the extracted sequences based on the provided IDs.",
            "tool": "seqio_tool"
          }
        }
      }
    ],
    "sites": [
      {
        "site_id": "local",
        "status": {
          "$numberInt": "1"
        }
      }
    ]
  }
```
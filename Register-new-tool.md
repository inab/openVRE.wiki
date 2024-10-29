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
          "queue": "local_disc4all.q",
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
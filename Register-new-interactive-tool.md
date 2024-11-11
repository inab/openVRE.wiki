# Installing and Instantiating a New Interactive Tool in openVRE

This guide walks you through the steps to add a new tool to the openVRE, configure it, and ensure its proper integration with the system. You will need to follow these instructions to set up the tool directory, configure the tool’s PHP files for input/output handling, and add the necessary information to MongoDB collections.
The working directory for this tutorial is the _dockerized_vre_ from the previous step of [installing the Dockerized version of VRE]() and [Creating a Dockerized VRE adapted tool]().
In this step, we are gonna take as an example a VTK Viewer, which is a stand-alone instantiation of Paraview Visualizer for _OBJ, STL and PTH_ files.

## Step 1: Create Tool Directory and Initial Files

1. **Create Tool Directory:** 

Navigate to _volumes/openVRE/tools/_ and create a new directory for your tool. For example, if you're adding a tool called _vtk_viewer_, run the following:

```
mkdir volumes/openVRE/tools/vtk_viewer
```

2. **Create Required Files:**
Inside the new tool directory, ensure you have the following structure:

```
volumes/openVRE/tools/vtk_viewer/
├── input.php
├── output.php
└── assets/
    └── home/
        └── index.html
```

You can use the _**tool_skeleton**_ directory as a template, but ensure that the content of these files matches the specific needs of your new tool.


##  Step 2: Modify `_input.php_` to Handle Tool Requirements

In this step, you will modify the _input.php_ file to properly handle the tool’s input based on the MongoDB data structure and collection we are gonna update as last step.

1. Find the **Tool ID Section**: Open _input.php_ and locate the line that retrieves the tool details. Modify the **$toolId** to match your tool’s ID.

```
$toolId = "vtk_viewer";  // Change this to your tool's ID
```

**The $tool_id would be the _id in the MongoDB Tools collections, so make sure they are matching!**


2. **Handle Input Files:**

In the section where the input files are handled, update the code to dynamically show and retrieve the file based on file types from MongoDB. Specifically, you’ll need to access the `data_type` collection to match the file types required by your tool. In this example, the _input_file_ is gonna a single one, since the visualizer is gonna process one file at a time. 

**Original tool_skeleton code:**
```
<?php if( $_REQUEST["op"] == 0 ) { ?>
    <div class="col-md-12">
        <?php $ff = matchFormat_File($tool['input_files']['your_input_file_name']['file_type'], $inPaths); ?>
        <?php InputTool_printSelectFile($tool['input_files']['your_input_file_name'], $rerunParams['your_input_file_name'], $ff[0], false, true); ?>
    </div>
<?php } ?>
```

**Modified code:**

```
<?php if( $_REQUEST["op"] == 0 ) { ?>
    <div class="col-md-12">
        <?php
            // Dynamically fetch file type from the MongoDB collection 'data_type'
            $fileType = matchFormat_File($tool['input_files']['object_file']['file_type'], $inPaths);
            InputTool_printSelectFile($tool['input_files']['object_file'], $rerunParams['object_file'], $fileType[0], false, true);
        ?>
    </div>
<?php } ?>
```



***
The tool will now fetch the `_file_type_` and `_data_type_` dynamically based on the MongoDB collection. You’ll need to replace your_input_file_name with the actual input file key as defined in your MongoDB tools collection.
***

## Step 3: Modify Assets (e.g., `index.html`, Images)

Next, modify the assets directory for your tool:

1. Update `index.html`:

Open `volumes/openVRE/tools/vtk_viewer/assets/home/index.html` and replace paths referencing the skeleton tool with your new tool’s paths.
For example:

```
<link rel="stylesheet" type="text/css" href="path_to_vtk_viewer/css/style.css">
<img src="path_to_vtk_viewer/img.png" alt="VTK Viewer">
<img src="path_to_vtk_viewer/logo.png" alt="VTK Viewer Logo">

```
2. **Change Images (if necessary)**:
 * If the images (`img.png`, `logo.png`) need to be updated for your tool, replace them in the `assets` folder with the appropriate images.
 * If you don’t need custom images, the default ones will be shown.

## Add the Tool to MongoDB Collection

To ensure your tool is integrated properly into the system, you need to add it to the MongoDB `tools` collection.

1. **Add Tool to MongoDB (via MongoDB Compass or JSON File):**
> * **Option 1: Add tool dynamically via MongoDB Compass:**
> > Open MongoDB Compass and navigate to the` tools` collection.


Standard MongoDB file
`
{
  "_id": "vtk_viewer",
  "name": "VTK Viewer",
  "title": "VTK Viewer",
  "short_description": "VTK Object Visualization tool",
  "long_description": "VTK Object Visualization tool",
  "url": "",
  "publication": "",
  "owner": {
    "author": "Maria Paola Ferri",
    "institution": "Barcelona Supercomputing Center",
    "contact": "maria.ferri@bsc.es",
    "url": ""
  },
  "status": 1,
  "external": true,
  "keywords": [
    "visualization",
    "simulation"
  ],
  "keywords_tool": [
    "VTK Viewer",
    "Visualization"
  ],
  "infrastructure": {
    "memory": 12,
    "cpus": 4,
    "interactive": "yes",
    "executable": "./paraview/bin/pvpython -m paraview.apps.visualizer",
    "clouds": {
      "local": {
        "launcher": "docker_SGE",
        "default_cloud": false,
        "queue": "queue.d"
      },
      "BSC_Marenostrum": {
        "launcher": "Slurm",
        "default_cloud": true,
        "queue": "standard"
      }
    }
  },
  "input_files": {},
  "input_files_public_dir": [
    {
      "name": "yaml_config",
      "description": "BioBB workflow config file",
      "help": "Some explanation about 'My Input 1' displayed to user in help tooltips ",
      "file_type": [
        "YAML"
      ],
      "data_type": [
        "configuration_file"
      ],
      "type": "hidden",
      "value": "biobb_disgenet/biobb-disgenet-setup.yaml",
      "required": true,
      "allow_multiple": false
    }
  ],
  "input_files_combinations": [
    {
      "description": "Retrieve DisGenet results",
      "input_files": [
        "yaml_config"
      ]
    }
  ],
  "arguments": [],
  "has_custom_viewer": false,
  "output_files": [
    {
      "name": "output_file_path",
      "required": true,
      "allow_multiple": false,
      "file": {
        "file_type": "TXT",
        "data_type": "variants",
        "meta_data": {
          "visible": true,
          "description": "Here goes a short description of what this output file contains",
          "tool": "biobb_disgenet"
        }
      }
    }
  ],
  "sites": [
    {
      "site_id": "marenostrum",
      "status": 0
    },
    {
      "site_id": "local",
      "status": 0
    }
  ]
}`


* add the tool to mongo
* add file_type and data_type to mongo for file reference in file_inputs  
* make sure image has not tag ":"
* add the directory to 
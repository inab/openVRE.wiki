
Standard MongoDB file

`{`
  `"_id": "vtk_viewer",`
  `"name": "VTK Viewer",`
  `"title": "VTK Viewer",`
  `"short_description": "VTK Object Visualization tool",`
  `"long_description": "VTK Object Visualization tool",`
  `"url": "",`
  `"publication": "",`
  `"owner": {`
    `"author": "Maria Paola Ferri",`
    `"institution": "Barcelona Supercomputing Center",`
    `"contact": "maria.ferri@bsc.es",`
    `"url": ""`
  `},`
  `"status": 1,`
  `"external": true,`
  `"keywords": [`
    `"visualization",`
    `"simulation"`
  `],`
  `"keywords_tool": [`
    `"VTK Viewer",`
    `"Visualization"`
  `],`
  `"infrastructure": {`
    `"memory": 12,`
    `"cpus": 4,`
    `"interactive": "yes",`
    `"executable": "./paraview/bin/pvpython -m paraview.apps.visualizer",`
    `"clouds": {`
      `"local": {`
        `"launcher": "docker_SGE",`
        `"default_cloud": false,`
        `"queue": "queue.d"`
      `},`
      `"BSC_Marenostrum": {`
        `"launcher": "Slurm",`
        `"default_cloud": true,`
        `"queue": "standard"`
      `}`
    `}`
  `},`
  `"input_files": {},`
  `"input_files_public_dir": [`
    `{`
      `"name": "yaml_config",`
      `"description": "BioBB workflow config file",`
      `"help": "Some explanation about 'My Input 1' displayed to user in help tooltips ",`
      `"file_type": [`
        `"YAML"`
      `],`
      `"data_type": [`
        `"configuration_file"`
      `],`
      `"type": "hidden",`
      `"value": "biobb_disgenet/biobb-disgenet-setup.yaml",`
      `"required": true,`
      `"allow_multiple": false`
    `}`
  `],`
  `"input_files_combinations": [`
    `{`
      `"description": "Retrieve DisGenet results",`
      `"input_files": [`
        `"yaml_config"`
      `]`
    `}`
  `],`
  `"arguments": [],`
  `"has_custom_viewer": false,`
  `"output_files": [`
    `{`
      `"name": "output_file_path",`
      `"required": true,`
      `"allow_multiple": false,`
      `"file": {`
        `"file_type": "TXT",`
        `"data_type": "variants",`
        `"meta_data": {`
          `"visible": true,`
          `"description": "Here goes a short description of what this output file contains",`
          `"tool": "biobb_disgenet"`
        `}`
      `}`
    `}`
  `],`
  `"sites": [`
    `{`
      `"site_id": "marenostrum",`
      `"status": 0`
    `},`
    `{`
      `"site_id": "local",`
      `"status": 0`
    `}`
  `]`
`}`
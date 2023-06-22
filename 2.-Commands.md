The program includes five terminal commands, summarized below. Instructions on how to use them found in the USE section.

### nanometa-new 

Creates a new project in the user specified path, and a config file for the project. MUST BE AN ABSOLUTE PATH!

&emsp;&emsp;*-p*,&emsp;&emsp;*--path*,&emsp;&emsp;The name of the new project directory.

&emsp;&emsp;&emsp;&emsp;*$ nanometa-new --path /home/path/to/project*

### nanometa-blastdb 

Builds the BLAST databases used for validation. Specifications on files that should be in the input folder are found in the USE section below.

&emsp;&emsp;*-i*,&emsp;&emsp;*--input_folder*,&emsp;&emsp;The directory containing the refseqs for validation.

&emsp;&emsp;&emsp;&emsp;*$ nanometa-blastdb --input_folder /home/path/to/refseqs*

### nanometa-pipe 

&emsp;&emsp;Runs the backend. User needs to be in the folder containing the config file for the project.

&emsp;&emsp;&emsp;&emsp;*$ nanometa-pipe*

### nanometa 

&emsp;&emsp;Runs the GUI. User needs to be in the folder containing the config file for the project.

&emsp;&emsp;&emsp;&emsp;*$ nanometa*

### nanometa-sim 

A nanpopore simulator that can be used to test the program. It mimics the Nanopore batch files output by copying fastq.gz test files into a simulated output folder on a set time interval.

&emsp;&emsp;*-i*,&emsp;&emsp;*--input_folder*,&emsp;&emsp;The directory containing test data.

&emsp;&emsp;*-o*,&emsp;&emsp;*--output_folder*,&emsp;&emsp;The simulated nanopore output directory.

&emsp;&emsp;&emsp;&emsp;&emsp;*--min_delay*,&emsp;&emsp;The lower limit to the interval (in minutes). Can be a float. Default = 1.

&emsp;&emsp;&emsp;&emsp;&emsp;*--max_delay*,&emsp;&emsp;The upper limit to the interval (in minutes). Can be a float. Default = 2.

&emsp;&emsp;&emsp;&emsp;*$ nanometa-sim -i /home/path/to/test/files -o /home/path/to/simulated/nanopore/output --min_delay 1 --max_delay 2*
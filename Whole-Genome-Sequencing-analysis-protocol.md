# minION data analysis

## **1.**     **Introduction**

The following instructions will show how to download raw data from the minION Mk1C and analyze it using the Orfeo cluster from Area Science Park. If you don’t have access to Orfeo, please follow the instructions at: [https://orfeo-doc.areasciencepark.it/user-instructions/](https://orfeo-doc.areasciencepark.it/user-instructions/).

## **2.**     **Data download**

First, we need to move the data from the minION Mk1C to Orfeo in order to begin the first steps of the analyses and to free space on the minION Mk1C disk. To do so, we need to connect the minION to the Burlo internet line through an ethernet cable. Bring the minION to room **“LAB2043”** and connect it to port 48 using the ethernet cable present in the closet of room “LAB2043”. The ethernet port is on the right side of the minION.

Once the minION is connected to port 48, also connect the power cable to the minION and then turn it on. Once the minION is on (the GUI* should appear on the screen), go to your pc and open the terminal. Then access remotely to the minION using the following commands:

          ssh minit@10.23.4.185

and then digit the password: “minit”.

Once you’ve logged in, navigate to the /data partition using `cd /data` and `ls` to visualize all the folders in the data partition. Once you have located the folder of your experiment, evaluate the amount of raw data produced using `du -sh {your_folder}/` (substitute {your_folder} with the name of the folder in which data are stored). Usually, a good sequencing run produces 150-200 GB of raw data (considering one sample). We can deduce the coverage at this stage by dividing the amount of raw data by 40. E.g. 200 GB/40 = 5X coverage**.

Now, we can finally transfer the data using the following command:
`rsync -avPc {your_folder} {orfeo_username}@195.14.102.215:{your_orfeo_folder}/.`


The command will automatically check for data integrity by calculating the md5 signatures and then transfer the data. 

*GUI* * = Graphical User Interface.
** Consider this as an empirically derivated rule, just to have an initial idea. Coverage will be properly calculated in the following steps.

## **3. Data Analysis**

Data analysis of minION long-read WGS data will follow the usual step of a secondary analysis of NGS data: 

1. Quality control/ Trimming
2. Alignment
3. Variant Calling

with the only difference in the variant calling, in which only Structural Variant will be called.
All these steps will be performed by a Snakemake pipeline available at https://github.com/lisosome/minION_snakemake.git. 

### **3.1 Code download**

To download the code, just use the following code:
```
# Access orfeo with your credentials
ssh {username}@195.14.102.215
cd {your_folder}; git clone https://github.com/lisosome/minION_snakemake.git
```
The folder "minION_snakemake" will be created inside `{your_folder}`

### **3.2 Snakemake installation**

To be able to execute the pipeline, we need Snakemake (the pipeline has been tested with version 6.15), so to install Snakemake we will use conda:

```
#In Orfeo

module load conda
cd {your_folder}/minION_snakemake
conda env create -f snakemake.yaml
```

To check the correct installation of the environment, use: `conda env list`. If the environment has been correctly installed, you will see an environment called "snakemake".

### **3.3 Pipeline configuration**

To launch the pipeline, we need to provide a proper configuration. We can configure our pipeline using the "config.yaml" file in the config folder. In this file, we will need to provide:
- Under the "paths" section:
	- Absolute path of the folder in which the raw data are stored (the folder in which we transferred the data from the minION)
	- Absolute path of the folder in which we will execute the analyses
	- Absolute path of the folder in which the log files for each single rule will be stored
- Under the "names" section:
	- code of the sample we are analysing (or prefix we want to give to the output files)
- Under the "guppy" section:
	- Absolute path of the config file needed by guppy
- Absolute path of the reference fasta we will use for the analyses (default: hg38). Usually, is better to avoid references with alternative contigs, to have a better alignment.

### **3.4 Pipeline execution**

Once the pipeline has been configured, it's time to launch the workflow. First, let's launch a dry-run to see if everything is set correctly:

```
module load conda;conda activate snakemake

Logs=/orfeo/cephfs/home/burlo/nardone/analyses/minION/test_run/Logs
mkdir -p ${Logs}
cores=10
log_name="test_sample"
base_folder=/orfeo/cephfs/home/burlo/nardone/pipelines/minION_workflow
snakeF=${base_folder}/Snakefile
config=${base_folder}/config/config.yaml

snakemake -n -r -p \
-s ${snakeF} \
--configfile ${config} \
--use-envmodules --keep-going -j ${cores} --use-conda \
--cluster "sbatch -J {rule}.{jobid} -o ${Logs}/${log_name}.log -e ${Logs}/${log_name}.err -p {resources.partition} -c {resources.cpus_per_task} \
--mem={resources.mem_mb}mb --ntasks-per-node=1 --time={resources.runtime}"
```

Let's analyse this block of code line by line:
- `module load conda;conda activate snakemake`: This line will activate the conda module on Orfeo and activate the Snakemake environment.
- `Logs=/orfeo/cephfs/home/burlo/nardone/analyses/minION/test_run/Logs`: This line will define the name of a folder that will store the log files of the jobs submitted by the pipeline.
- `mkdir -p ${Logs}`: This line will create the folder defined in the previous line.
- `cores=10`: This line will define the variable `${cores}` that will be expanded in the next lines.
- `log_name="test_sample"`: This line will define the name of the log files of jobs submitted by the pipeline
- `base_folder`: This will define a variable that specifies the folder in which most of the files are based
- `snakeF`: This line specifies the location of the snakefile that we want to execute
- `config`: This line specifies the location of the config file of the pipeline
- `snakemake`: This line is the beginning of the snakemake command line. The following lines are separated by "\\" to be easier to read and explain but will be interpreted as a single line by the shell. The arguments used are:
	- `-n`: Activates the dry-run
	- `-r`: Print the reason for each executed rule
	- `-p`: Print out the shell commands that will be executed
	- `-s`: Specify the path of the Snakefile
	- `--configfile`: Specify the path of the config file
	- `--use-envmodules`: Use modules available on the cluster
	- `--keep-going`: Go on with independent jobs if a job fails
	- `-j`: Specify the maximum number of jobs to be submitted. This is set by the `${cores}` variable declared in the previous lines
	- `--use-conda`: If defined in the rule, run job in a conda environment
	- `--cluster`: Use the following code to launch a job in the cluster. Orfeo uses SLURM as a queue manager, so the following flags will specify the parameters of the job (exactly like the `qsub` command in apollo):
		- `-J {rule}.{jobid}`: Specify the jobs name. In this case, it will be the name of the rules executed and the ID of the job given by SLURM
		- `-o` and `-e`: Specify the name of the log and err files generated by the jobs, specified by the `${log_name}` variable declared before
		- `-p {resources.partition}`: Specify the name of the group of nodes that will execute the rules. This is already specified in the resources section of each rule
		- `-c {resources.cpus_per_task}`: Number of cores to use for the job. Already specified by each rule
		- `--mem={resources.mem_mb}mb`:  Mb of memory allocated for each job. Already specified by each rule
		- `--ntasks-per-node=1`: Select the number of tasks per node
		- `--time={resources.runtime}`: Specify the time limit for each job. Already specified by each rule

When executing the dry run, the structure of the DAG of jobs and each single command of each rule will appear on the screen.

Now everything is ready for the pipeline execution. Enter a new screen or a tmux session and execute the following code:
```
module load conda;conda activate snakemake

Logs=/orfeo/cephfs/home/burlo/nardone/analyses/minION/test_run/Logs
mkdir -p ${Logs}
cores=10
log_name="test_sample"

snakemake -r -p \
-s /orfeo/cephfs/home/burlo/nardone/pipelines/minION_workflow/Snakefile \
--configfile /orfeo/cephfs/home/burlo/nardone/pipelines/minION_workflow/config/config.yaml \
--use-envmodules --keep-going -j ${cores} --use-conda \
--cluster "sbatch -J {rule}.{jobid} -o ${Logs}/${log_name}.log -e ${Logs}/${log_name}.err -p {resources.partition} -c {resources.cpus_per_task} --mem={resources.mem_mb}mb --ntasks-per-node=1 --time={resources.runtime}"
```
During the pipeline execution, you can monitor the state of the jobs that are being launched using `squeue -u {username}`

## **4. Output**

The pipeline will generate the following folders and files:

```
├── 0.RAW.DATA
|	└── Soft link of all pod5/fast5 files in the raw data
├── 1.BASECALLING # Super high quality re-basecalled pod5/fast5
|	├── pass/
|	└──	fail/
├── 2.TRIMMING
|	└── {sample_name}.trimmed_and_clean.fastq
├── 3. ALIGNMENT
|	├── {sample_name}.minimap.bam
|	├── {sample_name}.minimap.bai
|	└── coverage/
|		├── {sample_name}.mosdepth.global.dist.txt
|		└── {sample_name}.mosdepth.summary.txt
└── 4.VARIANT_CALLING
	├── {sample_name}.no_qc.vcf.gz
	└── {sample_name}.no_qc.vcf.gz.tbi
```
### **4.1 0.RAW.DATA folder**

This folder will store the soft links of all pod5/fast5 files present in the raw data

### **4.2 1.BASECALLING folder**

This folder will store the reports and log files produced by guppy during the basecalling. The basecalling will create two folders, "pass" and "fail," that will store respectively the high-quality pod5/fast5 files that will be further analysed and the low-quality pod5/fast5 files that don't pass guppy's quality check.

### **4.3 2.TRIMMING folder**

This folder will store a trimmed fastQ, storing only high-quality reads and without adapters and/or DNA CS.

### **4.4 3.ALIGNMENT folder**

This folder will store the bam and bai files created using minimap2 and the coverage folder, in which two files with the coverage calculation performed by mosdepth will be created.

### **4.5 4.VARIANT_CALLING folder**

This folder will store the VCF and its index created by sniffles2.
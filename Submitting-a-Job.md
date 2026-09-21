# Jobs on HTCondor

Submitting a job on HTCondor involves two paired files that split responsibilities:

- A **`.sub` file** (aka the wrapper). It tells HTCondor what executable to run, what resources to reserve, and where to send output.
- A **`.sh` file** (aka the executable). This is where the actual work happens (activating conda, running Python, processing data).

Keeping them separate is intentional:

- The `.sub` file changes often (tuning CPU/memory, excluding a bad node) without touching your actual analysis code.
- The `.sh` file changes when your analysis changes, without needing to touch scheduling logic.

---

## Anatomy of a `.sub` File

A `.sub` file (HTCondor submit description file) tells HTCondor **what to run**, **what resources it needs**, and **where to send output**. This page breaks down the common directives.

### Basic Structure

Every submit file needs at minimum an `executable` and a `queue` statement. Everything else configures resources, logging, and how arguments get passed in.

| Directive | Purpose |
|---|---|
| `executable` | Path to the script that HTCondor should run |
| `arguments` | Variables passed to the script |
| `environment` | Environment variables set inside the job |
| `request_cpus` | Number of CPU cores to reserve |
| `request_memory` | RAM to reserve |
| `request_disk` | Scratch disk space to reserve |
| `request_gpus` | Number of GPUs to reserve |
| `requirements` | How to restrict which machines can run the job |
| `output` / `error` / `log` | Paths for stdout, stderr, and HTCondor's log |
| `queue` | Submits the job or a batch of jobs |

### Example `.sub` Script

Here is an example `.sub` script:

```bash
environment = "HOME=$ENV(HOME)"
executable = $ENV(HOME)/esm_embed/run_esm2_to_embed.sh
arguments  = $(fasta_file)


requirements = TotalGPUS > 0 && (CUDACapability >= 6.0) && (Machine != "CRUSH-NODE-10-5-5-5")
+request_gpus  = 1
request_cpus   = 6
request_memory = 20GB
request_disk   = 5GB

output = $ENV(HOME)/esm_embed/logs/esm2_$(Cluster)_$(Process).out
error  = $ENV(HOME)/esm_embed/logs/esm2_$(Cluster)_$(Process).err
log    = $ENV(HOME)/esm_embed/logs/esm2_$(Cluster)_$(Process).log

queue fasta_file matching $ENV(HOME)/esm_embed/fastas/to_run/*.fasta
```

**What's happening here:**

- `environment = "HOME=$ENV(HOME)"` sets your `HOME` environment variable from the submit machine into the job's environment so the job knows where your home directory is.
- `executable` points to the `.sh` script that does the actual work (see [[the .sh file section|Submitting-a-Job#anatomy-of-a-sh-file]] below).
- `arguments = $(fasta_file)` means a fasta is passed into the script as a variable.
- `Requirements` restricts this job to nodes that actually have GPUs (`TotalGPUS > 0`), with compute capability 6.0+ (`CUDACapability >= 6.0`), while excluding one known-bad node.
- `+request_gpus = 1` requests a single GPU **per job**. If submitting 3 jobs, your overall batch will have 3 GPUs attached to it.
- `request_cpus`, `request_memory`, `request_disk` reserve the remaining resources.
- `output`/`error`/`log` use `$(Cluster)_$(Process)` as the filename so each job in the batch gets uniquely named log files
- `queue fasta_file matching ...*.fasta` submits one job **per file** found in that folder

### Requesting Resources

`request_cpus`, `request_memory`, `request_disk`, and `request_gpus` tell HTCondor how much of each resource to reserve for your job. Getting these right matters for two reasons:

1. **Under-requesting** can cause your job to fail or run slowly.
2. **Over-requesting** wastes shared resources and may cause issues matching your job to an available node.

Here's some advice to get started:

- **CPUs:** Most scripts only use **1 core** unless specifically written for multiprocessing/parallel support. If you're not sure, start with `request_cpus = 1` or `request_cpus = 2`.
- **Memory:** Size to your **largest** expected file. `request_memory = 10GB` is probably a reasonable starting point.
- **GPUs:** Request one (see [+request_gpus](#request_gpus) below). Almost no analysis outside of deep learning is set up to split a single analysis over multiple GPUs. The speed-up from HTC will be seen with multiple jobs each requiring 1 GPU.

**Reminder**: Requesting additional resources won't make your analysis go faster if the underlying script doesn't use them. For instance, if you request 50 CPUs for a process that only does one calculation at a time, then 49 CPUs are idle doing nothing. You need to write scripts that take advantage of multi-core resources from the start by breaking your pipeline down.

#### Places that you may be able to optimize workflows:
- Locations you can 'pause' your analysis. Saving a set of images or output files to storage and then kicking off secondary script is often better and more efficient than trying to do everything all at once (ie: I run an Re analysis on all my simulations (1800 sequences x 3 replicates x 5 conditions) and save the output as a .npy file.  Then I run a npy_to_csv script, which takes seconds. Running the full analysis serially would take ~24 hours).
- Requesting too many resources means your job may not get picked up or prioritized. The goal is many tiny jobs and flooding the field, not few massive jobs.

#### `+request_gpus`

Per the [OrangeGrid GPU Resources docs](https://docs.syr.edu/ResearchComputing/resources/orangegrid-specifications#gpu-resources), a GPU job on OrangeGrid needs **two lines, both required**:

```
Requirements = TotalGPUS > 0 #restricts jobs to only GPUs
+request_gpus = 1 #tells how many GPUs it needs
```

Sometimes your job will land on a GPU with an old version of CUDA or not enough memory. You can specify requirements with:

```
Requirements = TotalGPUS > 0 && CUDADriverVersion >= 12.0 #restricts to GPUs with CUDA > version 12
```

or

```
 Requirements = TotalGPUS > 0 && CUDAGlobalMemoryMb >= 40000 #restricts to GPUs with at least 40GB of GPU memory
```

If your job isn't being picked up, try `condor_q -better-analyze <jobid>` to analyze idle job.

#### How do I optimize the requested resources?

Submit a small test on 1-2 constructs/images/etc, and check the `.log` file with `tail -n 9 {filename}.log`. Here's an example of showing how HTCondor reports peak usage:

```
	Partitionable Resources :    Usage  Request Allocated Assigned
	   Cpus                 :                 4         4 
	   Disk (KB)            :        1  5242880   5268170 
	   Gpus (Average)       :                 1         1 "GPU-e42f3a5a"
	   Memory (MB)          :     4004    20480     20480 

```

### Queue Statement Variants

The `queue` line is what actually submits jobs, and it comes in a few forms:

**1. Queue one job with no variables:**

```bash
queue
```

Submits exactly **one** job using whatever is already written in `executable` and `arguments`

**2. Multiple identical copies:**

```bash 
queue 5
```

Submits **5 identical jobs**. Useful if your script has some randomness inside it (e.g. different random seeds each run).

**3. Looping over a SHORT explicit list:**

```bash
queue data in (Dataset1, Dataset2, Dataset3)
```

Submits **3 jobs**, one per item in the list. Inside the `.sub` file, `$(data)` becomes `Dataset1` in job 1, `Dataset2` in job 2, `Dataset3` in job 3.

**4. Looping over a list stored in a separate file:**

```bash
queue protein from protein_list.txt
```

Same idea as #3, but the values live in a separate text file (`protein_list.txt`), one value per line. Better than #3 once your list gets long, or if you want to regenerate the list without editing the `.sub` file itself.

**5. Looping over multiple variables at once, from a file:**

```bash
queue trial,protein from trials_proteins.txt
```

Same as #4, but each line of the file has **two comma-separated values**, unpacked into **two variables**. This is how you sweep combinations (e.g. multiple replicates × multiple constructs) without writing out every job by hand. Can expand to as many variables as you wish.

See [CALVADOS example](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines/CALVADOS) for how I've set this up.

**6. Looping over files that match a pattern:**

```bash
queue fasta_file matching to_run/*.fasta
```

Instead of a fixed list, this looks at the **filesystem** and queues one job **per file** that matches the wildcard pattern. If `to_run/` contains `human.fasta`, `mouse.fasta`, and `yeast.fasta`, this queues 3 jobs, with `$(fasta_file)` set to the full path of each matching file in turn.

See [esm example](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines/esm_embed) for how I've set this up.

#### Quick comparison

| Pattern | Use when... |
|---|---|
| `queue` | You just want to run the job once |
| `queue N` | You want N identical copies (e.g. random seeds) |
| `queue var in (...)` | Small, fixed list you're happy to type inline |
| `queue var from file.txt` | Longer list, one value per line, kept in a separate file |
| `queue var1,var2 from file.txt` | Sweeping combinations of 2+ variables together |
| `queue var matching pattern` | You want "one job per file in this folder," no list file to maintain |

### Common issues

- Excluding a bad node (e.g. `Machine != "CRUSH-NODE-10-5-5-5"`) is a good pattern if you find that specific nodes cause failures. You can tell this is happening when jobs finish instantly. Check the `.log` file for which node it was on. If that fails, try `condor_history -l <ClusterId>.<ProcId>`.
- `queue ... matching` submits a job per file at submission time. If you add new files to the directory after submission, you'll need to resubmit to pick them up.
- Log directories must exist before submission, HTCondor won't create the `logs/` folder.
- Sometimes your job will land on a GPU with an old version of CUDA. You can specify requirements as `Requirements = CUDADriverVersion >= 12.0` with the version you need to bypass the error.

---

## Anatomy of a `.sh` File
The `executable` line in a `.sub` file points to a `.sh` script, which contains the details of what to run. This is usually any prep you would do on the command line before an analysis.

### What the `.sh` script usually contains: 
- Activating the correct conda environment 
- `cd`-ing into the right working directory
- Mapping arguments to the actual script


### Example `.sh` script:
```
#!/bin/bash

FASTA_FILE=$1
BASENAME=$(basename "$FASTA_FILE" .fasta)
SPECIES_NAME=$(echo "$BASENAME" | sed -E 's/_chunk[0-9]+$//')
OUTPUT_DIR="$HOME/esm_embed/output_pt/${SPECIES_NAME}"

echo "Starting: $SPECIES_NAME"
echo "FASTA: $FASTA_FILE"
echo "Output: $OUTPUT_DIR"

# activate conda
eval "$(/home/$(whoami)/miniconda3/bin/conda shell.bash hook)"
conda activate esm2


mkdir -p "$OUTPUT_DIR"

python "$HOME/esm_embed/esm/scripts/extract.py" esm2_t33_650M_UR50D \
    "$FASTA_FILE" \
    "$OUTPUT_DIR" \
    --repr_layers $(seq 0 33) \
    --include mean per_tok \
    --toks_per_batch 4096 \
    --truncation_seq_length 3000

echo "Done: $SPECIES_NAME"
```

**What's happening here:**
- `#!/bin/bash`: Tells the system to run this script with `bash`. Every `.sh` file needs this as its first line.
- `FASTA_FILE=$1`: Takes the one argument passed from the .sub (see [Example .sub Script](#example-sub-script)) and sets it as a variable
- `BASENAME=$(basename "$FASTA_FILE" .fasta)`: gets the filename without extension
- `SPECIES_NAME=$(echo "$BASENAME" | sed -E 's/_chunk[0-9]+$//')`: sets species name without trailing `_chunkN` if present.
- `OUTPUT_DIR="$HOME/esm_embed/output_pt/${SPECIES_NAME}"`: specifies a path for per-species output.
- `eval "$(/home/$(whoami)/miniconda3/bin/conda shell.bash hook)"` and `conda activate esm2`: activates the `esm2` conda environment. This two-step pattern (rather than a plain `conda activate`) is needed because HTCondor jobs run in a non-interactive shell, where `conda activate` alone fails.
- `mkdir -p "$OUTPUT_DIR"`: creates the output directory.
- `python ".../extract.py" esm2_t33_650M_UR50D "$FASTA_FILE" "$OUTPUT_DIR" ...` : star the python script. 

### Common issues

- Script must be executable. If the job fails immediately with a permissions error, run `chmod +x your_script.sh` before submitting.
- Argument order matters. `$1`, `$2`, etc. must match the order listed in the `.sub` file's `arguments` line. 
---
*** Please see [Examples](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines) for different pipelines on OrangeGrid ***

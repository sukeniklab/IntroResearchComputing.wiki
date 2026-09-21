### What is a computer? 

Before getting into cluster-specific terms, it helps to break down what a computer actually is, since you'll be requesting different resources when running jobs.

A computer needs a few basic things to do work:
 - A processor (CPU or GPU): what does the actual computation 
 - Memory (RAM): temporary storage while the CPU/GPU works 
 - Storage: where files live 

#### CPUs vs GPUs 
- **CPU**: a small number cores, good at handling varied, sequential steps (general-purpose work).
- **GPU**: thousands of small, simple cores, good at one very specific kind of speedup: applying the *same* simple operation to a huge amount of data **all at once, simultaneously**

---

### High Throughput Computing (HTC)

OrangeGrid, SU's HTC system, is built from whatever hardware is available. These can be old servers, some new servers, some with GPUs and some without, and some are even borrowed idle desktop computers. Rather than trying to make all of this hardware identical, OrangeGrid embraces the mismatch: every job you submit gets independently matched to *whichever* node can satisfy what that specific job needs. This enables you to get a ton of independent jobs done fast as opposed to waiting for hours for serial jobs to complete.  (ie: the human proteome has ~20,000 proteins.  Embedding with ESM2 serially takes about 30 hours, but breaking the sequences into smaller jobs makes this happen in ~20 minutes.)

Here's how this works:

```
               HTC CLUSTER — HETEROGENEOUS RESOURCE POOL
 ┌───────────────────────────────────────────────────────────────────────┐
 │  Nodes can be a MIX of hardware (old/new, with/without GPUs,          │
 │  borrowed from idle desktops                                          │
 │                                                                       │
 │                                                                       │
 │   ┌─────────────────┐                                                 │
 │   │  SUBMIT NODE    │  ← where you queue up all your jobs             │
 │   └────────┬────────┘                                                 │
 │            ▼                                                          │
 │   ┌──────────────────────┐                                            │
 │   │  HTCONDOR MATCHMAKER │  ← reads each job's REQUIREMENTS           │
 │   └──────────┬───────────┘                                            │
 │              │  matches job → whichever machine satisfies it          │
 │              ▼                                                        │
 │   ┌────────┐  ┌────────┐  ┌────────┐  ┌─────────┐  ┌────────┐         │
 │   │ NODE A │  │ NODE B │  │ NODE C │  │ NODE D  │  │ NODE E │         │
 │   │ 8 core │  │32 core │  │16 core │  │ 4 core  │  │64 core │         │
 │   │ 16GB   │  │128GB   │  │ 64GB   │  │  8GB    │  │256GB   │         │
 │   │ no GPU │  │2 GPUs  │  │ 1 GPU  │  │ no GPU  │  │4 GPUs  │         │
 │   │ (old   │  │(newer  │  │        │  │(borrowed│  │(GPU    │         │
 │   │ server)│  │ server)│  │        │  │ desktop)│  │ server)│         │
 │   │        │  │        │  │        │  │         │  │        │         │
 │   │ Job 17 │  │ Job 44 │  │ Job 91 │  │ (idle)  │  │ Job 12 │         │
 │   └────────┘  └────────┘  └────────┘  └─────────┘  └────────┘         │
 │                                                                       │
 │   Nodes never need to match each other — only need to individually    │
 │   satisfy whatever job gets sent their way.                           │
 └───────────────────────────────────────────────────────────────────────┘
```

After logging in:

1. You submit your job from the **head node**. This is where your datafiles and submit files live.
2. The **HTCondor matchmaker** determines what resources your submit files specify (see [[Anatomy of a .sub File|Submitting-a-Job#anatomy-of-a-sub-file]]) and decides which node your job is allowed to land on.
3. Whichever node satisfies those requirements picks up your job and runs it, independently of every other node.


#### When do I use HTC (OrangeGrid) resources?
- You have hundreds or thousands of independent jobs that each need a single node/GPU
- Jobs can be paused and restarted on different computer hardware 
- Total throughput time matters more than a single job's speed

---
### High Performance Computing (HPC)

Zest, our HPC system, purposely keeps its nodes **deliberately identical** on every node. That uniformity is what makes it possible for **multiple nodes to work together on a single job**, since Slurm can reserve an interchangeable block of matching nodes without worrying about one node being slower or differently configured than the others. This also helps with compiled programs (Gromacs) that isn't available through conda because we don't need to worry about the job ending up on an incompatible machine. (ie: MD simulations break the calculation into tiny subdomains to increase computational efficiency. Without identical nodes, the some subdomains will fail and the job will die.)


```
                HPC CLUSTER — HOMOGENEOUS RESOURCE POOL
 ┌───────────────────────────────────────────────────────────────────────┐
 │  All nodes are built IDENTICALLY on purpose, because the scheduler    │
 │  (Slurm) needs to reserve a matched block for one cooperative job.    │
 │                                                                       │
 │   ┌─────────────────┐                                                 │
 │   │  LOGIN NODE     │  ← where you type commands / submit jobs        │
 │   └────────┬────────┘                                                 │
 │            ▼                                                          │
 │   ┌─────────────────┐                                                 │
 │   │ SLURM SCHEDULER │  ← finds a block of MATCHING nodes              │
 │   └────────┬────────┘     (same CPU model, same RAM, same GPU type)   │
 │            ▼                                                          │
 │   ┌─────────┬─────────┬─────────┬─────────┐                           │
 │   │ NODE 1  │ NODE 2  │ NODE 3  │ NODE 4  │                           │
 │   │ 64 core │ 64 core │ 64 core │ 64 core │  ← IDENTICAL spec —       │
 │   │ 256GB   │ 256GB   │ 256GB   │ 256GB   │     interchangeable,      │
 │   │ 1 GPU   │ 1 GPU   │ 1 GPU   │ 1 GPU   │     so any node can run   │
 │   └────┬────┴────┬────┴────┬────┴────┬────┘     any part of the job   │
 │        └──────── HIGH-SPEED INTERCONNECT ────────┘                    │
 │                  (optional InfiniBand)                                │
 │                       │                                               │
 │         ┌────────────────────────────┐                                │
 │         │ SHARED PARALLEL FILESYSTEM │  ← all nodes read/write the    │
 │         └────────────────────────────┘     SAME data at the same time │
 └───────────────────────────────────────────────────────────────────────┘
```
After logging in: 

1. You submit your job from the **head node**.
2. The **Slurm scheduler** finds a **matched block** of identical nodes that are all available at the same time.
3. Those nodes are wired together with a **high-speed interconnect** (InfiniBand) that can constantly exchange data mid-computation between nodes.
4. All of them read and write to a **shared parallel filesystem**, allowing the nodes to collaborate on one calculation and pull the results from all the nodes. 


---

#### When do I use HPC (Zest) resources?
- The job needs multiple coordinated nodes simultaneously 
- You need identical hardware for the job to run
- The job is one large computation rather than many small ones


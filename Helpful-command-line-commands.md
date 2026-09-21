
## Navigation & File Basics

```bash
pwd                          # print working directory
ls                           # list all files in a directory
cd ..                        # jump back to previous directory
find . -name "*.pdb"         # find files by name pattern
```

---

## Disk Usage & Storage

```bash
du -sh *                     # size of each item in current dir, human-readable
quota -s                     # check your storage quota (common on shared HPC systems)
```

---

## Viewing & Editing Files

```bash
cat file.txt                 # print whole file
head -n X file.txt           # first X lines
tail -n X file.txt           # last X lines
wc -l file.txt               # count lines
ls file.txt | wc -l          # count how many files
diff file1.txt file2.txt     # compare two files
```

---

## Permissions

```bash
chmod +x script.sh           # make a script executable
```

---

## Signing into the cluster and transferring files to cluster

```bash
ssh username@host                             # connect to remote host
scp file.txt username@host:/path/to/dest/     # copy file to remote
scp username@host:/path/to/file.txt .         # copy file from remote
scp -r localdir/ username@host:/path/         # copy directory recursively
```

---

## HTCondor (OrangeGrid)
```bash
condor_q                        # your queue
condor_q -better-analyze <id>   # why a job isn't matching/running
condor_rm <clusterid>           # remove a job or cluster
condor_status                   # full cluster status
```




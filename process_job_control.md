# Process monitoring and job control

Run these commands in the same interactive Bash terminal:

```bash
ps
ps -f
top
sleep 120 &
jobpid=$!
ps -p "$jobpid"
jobs -l
fg
```

While `sleep` is in the foreground, press Ctrl+Z. Then run:

```bash
jobs
bg
jobs
kill "$jobpid"
wait "$jobpid"
jobs
```

Signal only the sleep process created for this exercise. Do not stop or kill system processes.

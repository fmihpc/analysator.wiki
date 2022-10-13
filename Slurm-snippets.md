## Array Jobs
Array jobs are quite handy for automating large batches.

### Post-processing after array jobs

Maybe you want to yet post-process the output from array jobs, e.g. after generating frames for an animation via an array job, you would like to call ffmpeg to make a whole movie out of the frames. Slurm allows for job dependencies: you may queue a job that launches only after some conditions on previous jobs have been met. For example, the below snippet goes into the array job script, and it launches a single instance of `do_whatever.sh` after all the array job tasks complete.

```
if [ $SLURM_ARRAY_TASK_ID -eq $SLURM_ARRAY_TASK_MIN ]
 then
  echo "setting a dependent job for task $SLURM_ARRAY_JOB_ID"
  sbatch --dependency=afterany:$SLURM_ARRAY_JOB_ID do_whatever.sh 
fi
```
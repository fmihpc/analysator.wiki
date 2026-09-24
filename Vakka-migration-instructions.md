# Update (September 24, 2026)

Turso login nodes will be switched to the new turso side on September 28, 2026.

# Update (August 21, 2026)

The old vakka filesystem will be set to read-only on September 15, 2026.

# General information about the data migration (June 2026)

The old Vakka filesystem, accessed as `/wrk-vakka` on the UH Turso cluster, will be decommissioned later this year. The plan is to wipe the hard drives of the filesystem and use them to expand the newer Vakka2 filesystem (accessed as `/turso`). Some of the data on the old filesystem has already been migrated, for instance everyone's home directories (which can now be found under `/turso/home/$USER/`). However, work directories (`/wrk-vakka/users/$USER/`) have not been migrated, and it is unclear if IT will do that at any point. Thus, the safest course of action at this point is to migrate your data yourself.

# Instructions for users

**You should do this if you have any data that you want to keep under `/wrk-vakka/users/$USER/` on Turso**

On the new Vakka2 filesystem, there are no longer restrictions about not putting a lot of data in your home directory. Thus, your work directory on the old Vakka should be copied to your home directory, e.g. under a subdirectory called `wrk` (so `/turso/home/$USER/wrk/`). This is also where you should put your working data in the future (unless using a separate group directory). Please do not put any new data under `/wrk-vakka` after you have completed the migration. If you wish to copy your data manually with your tool of choice, feel free to do so, but if not here is a simple guide for doing it with the rclone tool:

## Step 1:

From a turso login node, connect to Hile and open an interactive session on a compute node by running

```
ssh hile.cs.helsinki.fi
srun -C c -c 64 --mem=64G --pty bash
```

This may queue for a while if a lot of other people are using the compute nodes at the same time. If you don't get a node within a few minutes, try again later.

Then run

```
module use /appl/hile/rclone/modulefiles
module load rclone
```

to get access to the rclone tool.

The Hile nodes are more powerful than the turso login nodes, so it's recommended to do the transfer from there.

## Step 2:

To check whether you have any data in the old Vakka work directory, run

```
ls /wrk-vakka/users/$USER/
```

If the command complains that the directory does not exist, or you don't see anything there that you want to keep, you are done. If you do want to keep the contents, continue to step 3.

## Step 3:

First create the target directory if it doesn't already exist:

```
mkdir /turso/home/$USER/wrk
```

Then, to check the amount of data and number of files that would be transferred from the old Vakka to the new one, run

```
rclone copy /wrk-vakka/users/$USER/ /turso/home/$USER/wrk/ -P --checkers 16 --transfers 16 --dry-run
```

This uses the `rclone` tool to test what would happen if you copied everything from the first directory to the second (in this case, from your old Vakka work directory to a `wrk` directory under your home directory on the new filesystem). `-P` enables showing the transfer progress, this is how you see the amount of data and number of files that would be copied. `--checkers` and `--transfers` specify the number of processes used for checking and transferring files, respectively. If you did not connect to Hile but are running this from the Turso login node, you may need to use a smaller number like 4 instead of 16 for both. Finally, `--dry-run` specifies that no files should actually be transferred.

If this dry run shows that you have a large number of individual files (tens of thousands) or a large amount of data (100s of GB or more), consider cleaning up your work directory or zipping up small files.

## Step 4:

To actually transfer the files, run the command from step 3 but without the `--dry-run` flag. If you have a large amount of data, this may take a while (several hours). If you wish, you can cancel the transfer at any point and continue it later by running the command again.

Once the transfer completes and does not show any remaining errors, you are done. **But remember to exit out of the compute node by running `exit` or pressing CTRL+D**
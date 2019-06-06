# Version control with GitHub
## Useful commands
`git remote -v` shows where you can fetch and push from, should have GFDL (which is where you’re getting and updating the code from) as well as origin (your personal backup, can have multiple branches). Here is what my output looks like:
git branch (shows available branches as well as the branch you’re currently on)
```
git remote -v
GFDL	https://github.com/NOAA-GFDL/MOM6.git (fetch)
GFDL	https://github.com/NOAA-GFDL/MOM6.git (push)
origin	https://github.com/ElizabethYankovsky/MOM6.git (fetch)
origin	https://github.com/ElizabethYankovsky/MOM6.git (push)
```
To edit these, use (for example) `git remote rm origin` to remove a destination or `git remote add origin https://github.com/ElizabethYankovsky/MOM6.git` to add a destination.
`git branch` shows which branch you are presently on with an asterisk, as well as available branches. You should be on the working branch, keep dev/gfdl or dev/master unmodified, preserving the unaltered state of the model as you originally cloned it. 
```
git branch
  dev/gfdl
  dev/master
* myworkingbranch
```
`git checkout dev/gfdl` switches to the dev/gfdl branch.
`git log` shows the command history.
## Updating model code using GitHub:
First got to MOM6 directory, check which branch you’re on: `git branch`. You should be on your working branch. Switch to dev/gfld:
git checkout dev/gfdl
Now you want to pull the GFDL version which has all the updates.
git pull GFDL dev/gfdl
git pull does a git fetch followed by a git merge, if you don’t want to modify your dev/gfdl yet then only do the fetch (it’ll show how behind you are)
Then you want to merge the new head to your working branch:
checkout myworkingbranch
git merge dev/gfdl
search for >> and make changes so that everything is consistent.

# Submitting jobs
## Processor advice
Choosing the number of processors for a given run involves taking into account parallelization efficiency, wall time, and queue time of the proposed job. On Gaea, the maximum wall time for a given job is 16 hours. Queue time is related to the demand of resources at a given time as well as the priority of the submitted job. A rule of thumb for having a high parallelization efficiency for MOM6 or MITgcm simulations is based on the horizontal grid size. One should aim to have ~20 points per processor in x and in y (vertical dimension is not taken into account). For instance, if we have a 2D simulation with 640 points in x, 640/20=32 processors, or 1 node on Gaea C3. Also keep in mind that when we request nodes on Gaea, each node has a set number of processors per node (36 ppn on C4, 32 ppn on C3). If we requested 1 node on Gaea C3, we are granted 32 processors (so may as well use all 32 instead of 16, even if 16 is a bit more efficient). 

Let's say we have a 3D simulation with 640 points in x and 900 points in y. Based on the 20 points per processor rule, we would have 640/20=32 processors in x, and 900/20=45 processors in y, giving a peak efficiency at 32*45=1440 processors. However, if using twice as many processors will allow us to complete the simulation within 16 hours (one wall time block rather than having to restart), this is favorable in my experiences. When having expensive simulations, queue times are quite long and it's preferable to avoid restarts if possible, even if it means sacrificing a bit of efficiency. 

Here are a few examples of simulations that I have performed in MITgcm and MOM6 (sizes listed as x by y by z). 
Domain size 640x4x120: 32 processors
Domain size 1280x1x240: 64 processors
Domain size 640x900x120: 2560 processors 


# Useful commands


# Version control with GitHub

# Submitting jobs
## Processor advice
Choosing the number of processors for a given run involves taking into account parallelization efficiency, wall time, and queue time of the proposed job. On Gaea, the maximum wall time for a given job is 16 hours. Queue time is related to the demand of resources at a given time as well as the priority of the submitted job. A rule of thumb for having a high parallelization efficiency for MOM6 or MITgcm simulations is based on the horizontal grid size. One should aim to have ~20 points per processor in x and in y (vertical dimension is not taken into account). For instance, if we have a 2D simulation with 640 points in x, 640/20=32 processors, or 1 node. 
Let's say we have a 3D simulation with 640 points in x and 900 points in y. Based on the 20 points per processor rule, we would have 640/20=32 processors in x, and 900/20=45 processors in y, giving a peak efficiency at 32*45=1440 processors. However, if using twice as many processors will allow us to complete the simulation within 16 hours (one wall time block rather than having to restart), this is favorable in my experiences. When having expensive simulations, queue times are quite long and it's preferable to avoid restarts if possible, even if it means sacrificing a bit of efficiency. 
Here are a few examples of simulations that I have performed in MITgcm and MOM6:

# Useful commands


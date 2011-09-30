# Frequently Asked Questions
---

### How do I use the PBS submission system?

**Initializing the PBS system**

To enable the job submission system you need to first add PBS to the list of available modules.

    module add torque

if the above command results in an error, then please add the following snippet to your .bashrc file.

    # Setup the torque parallelization queue:
    if [ $BASH ] && [ $TERM == "xterm" ]
    then
    	source /etc/profile.d/modules.sh
    	if [ `hostname` == "ba3" ]
    	then
    		module list &> /tmp/tkp.ants.torquecheck.tmp
    		checkForTorque=`cat /tmp/tkp.ants.torquecheck.tmp | grep -c torque`
    		rm -f /tmp/tkp.ants.torquecheck.tmp
    		if [ $checkForTorque -lt 1 ]
    		then	
    			module add torque
    		fi
    	fi
    fi

**Submitting jobs**

There are multiple ways to submit jobs.

1. Easy way:

        /software/common/bin/ezsub -c "sleep 20" -n my_sleep_job

2. More flexible but complex way:

        echo "sleep 20" | qsub -V -N -m abe my_sleep_job

3. Even more flexible and complex way. First create a shell script (mysleepscript.sh).

        #!/bin/bash
        #PBS -V
        #PBS -N my_sleep_job
        #PBS -m abe
     
        sleep 20

   Then execute via qsub:

        qsub mysleepscript.sh

When you execute qsub processes above, it will send you emails indicating the submission, start and end of jobs. It will also generate files storing the stdout and stderr from each job. These will be stored in different locations depending on how you submitted the job. For (1) above it will be in $HOME/pbs and for 2 and 3 it will be in the job submission directory.

**Checking job/pbs status**

1. pbsnodes: This command will give you the status of the queueing system.
2. qstat: This will give you the status of the running jobs. The -f and -a flags give more/different info.
3. ~tkp/bin/iqstat: This will open an interactive terminal that will provide an interactive view of the status of the queue and running jobs.

**Deleting jobs**

1. Delete all your jobs:

        qdel all

2. Delete a specific job:

        qdel job_id (you can see your job ids by looking at qstat or iqstat)

   This is why it's important to name your job to reflect what it might be doing.


### How do I run an interactive job that uses a lot of memory and/or cpu?

In order to run interactive jobs you can call (the V flag passes your local environment variables to the job execution site):

    qsub -IV

which will return a terminal when a slot on the remote cluster is available. You can use this terminal to launch your interactive job. Please ensure that you do not leave this interactive job running. Currently there is no wall time to restrict how long a job runs, but we do not expect interactive jobs to run for more 2-3 hours. If we see long running interactive jobs, we will impose limitations.

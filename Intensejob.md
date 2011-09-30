## How to run an interactive job which requires significant cpu/memory?

In order to run interactive jobs you can call (the V flag passes your local environment variables to the job execution site):

    qsub -IV

which will return a terminal when a slot on the remote cluster is available. You can use this terminal to launch your interactive job. Please ensure that you do not leave this interactive job running. Currently there is no wall time to restrict how long a job runs, but we do not expect interactive jobs to run for more 2-3 hours. If we see long running interactive jobs, we will impose limitations.

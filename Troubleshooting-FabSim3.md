## Job execution

### Remote (MPI) job hangs when running FabSim.
There is a known issue when using OpenMPI and Ubuntu where several environment variables are required in the job to enable stable execution. By default, FabSim will rely on the paramiko library to do remote tasks, but paramiko will not load in some user-specific environment variables.

**Solutions**
1. Workaround: add the option "manual_ssh: true" for the respective machine in machines.yml. This will bypass paramiko and use direct SSH commands instead.
2. Solution: go to the results directory of your job and check "env.log" in there. Then type "env" in your local shell and compare the contents of your env with that of the job. Most likely at least one of your environment variables in your environment will have to be added to add that of your job to solve the problem. These can then be put in the "run_prefix" variable in machines.yml.
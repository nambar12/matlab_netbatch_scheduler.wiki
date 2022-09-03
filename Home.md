This following is a _rough_ diff between the LSF shared plugin scripts shipping in R2022b and Netbatch shared plugin scripts.  Any difference simply by name (LSF vs Netbatch) are omitted (e.g., in error messages)

### Key difference in functionality
* Opposite of MATLAB, a task is made up of 1+ jobs
* Netbatch requires that a feeder is started up (via nbfeeder) and then a task file is loaded (via nbtask)
* As of now (Sept 2022), Job Array support has not been added to independentSubmitFcn
* Rather than calling _ssh_ as the MPI launcher, we call _nbjob prun_.  This requires requesting +1 core to the MATLAB job.
* There doesn't appear to be any need to explicitly list each environment variable to be exported

### Files only in Netbatch
* Only in R2022b/netbatch/shared/: createTaskConfFile.m
* Only in R2022b/netbatch/shared/: extractTaskId.m
* Only in R2022b/netbatch/shared/: generateNetbatchProfile.m
* Only in R2022b/netbatch/shared/: getFeederName.m
* Only in R2022b/netbatch/shared/: initializeNetbatch.m
* Only in R2022b/netbatch/shared/: parallel_runner.sh

### diff lsf/shared/cancelJobFcn.m netbatch/shared/cancelJobFcn.m
```matlab
32a33
> feederName = getFeederName();
36c37
<     commandToRun = sprintf('bkill "%s"', schedulerID);
---
>     commandToRun = sprintf('nbjob remove --target %s %s', feederName, schedulerID);
45,49c46
<     % If a job is already in a terminal state, bkill will return a failed
<     % failed error code and cmdOut will be of the form:
<     % 'Job <7800>: Job has already finished'
<     % If this happens we do not consider the command to have failed.
<     if cmdFailed && ~contains(cmdOut, 'Job has already finished')
---
>     if cmdFailed
```

### diff lsf/shared/cancelTaskFcn.m netbatch/shared/cancelTaskFcn.m
```matlab
45c45,46
< commandToRun = sprintf('bkill "%s"', schedulerID);
---
> feederName = getFeederName();
> commandToRun = sprintf('nbjob remove --target %s %s', feederName, schedulerID);
54,58c55
< % If a job is already in a terminal state, bkill will return a failed
< % failed error code and cmdOut will be of the form:
< % 'Job <7800>: Job has already finished'
< % If this happens we do not consider the command to have failed.
< if cmdFailed && ~contains(cmdOut, 'Job has already finished')
---
> if cmdFailed
```

### diff lsf/shared/communicatingJobWrapper.sh netbatch/shared/communicatingJobWrapper.sh
```shell
30c30
< echo -e "The scheduler has allocated the following resources to this job (format is [hostname] [number of processors on host]):\n${LSB_MCPU_HOSTS:?"Host list undefined"}"
---
> echo -e "The scheduler has allocated the following resources to this job (format is [hostname] [number of processors on host]):\n${NB_PARALLEL_JOB_HOSTS:?"Host list undefined"}"
42a43,53
> HOSTS=`echo ${NB_PARALLEL_JOB_HOSTS} | tr " " ","`
> export HOSTNAME=`echo ${NB_PARALLEL_JOB_HOSTS} | awk '{print $1}'`
> 
> # Get dir name of the current script
> DIRNAME='/usr/bin/dirname'
> BASENAME='/bin/basename'
> if [ ! -x "$BASENAME" ]; then
>       BASENAME='/usr/bin/basename'
> fi
> BIN_DIR=`$DIRNAME "${BASH_SOURCE[0]}"`
> 
44c55,56
< CMD="\"${FULL_MPIEXEC}\" -bind-to core ${MPI_VERBOSE} \"${PARALLEL_SERVER_MATLAB_EXE}\" ${PARALLEL_SERVER_MATLAB_ARGS}"
---
> # Override default launcher, ssh, with call to 'nbjob prun'.
> CMD="\"${FULL_MPIEXEC}\" -bind-to core ${MPI_VERBOSE} -launcher-exec ${BIN_DIR}/parallel_runner.sh -hosts ${HOSTS} \"${PARALLEL_SERVER_MATLAB_EXE}\" ${PARALLEL_SERVER_MATLAB_ARGS}"


```

### diff lsf/shared/communicatingJobWrapperSmpd.sh netbatch/shared/communicatingJobWrapperSmpd.sh
```shell
79,80c79,81
<     # Use LSF's LSB_JOBID to calculate the port
<     SMPD_PORT=`expr ${LSB_JOBID} % 10000 + 20000`
---
>     # Use Netbatch's __NB_JOBID to calculate the port
>     ID=`echo ${__NB_JOBID} | cut -f 2 -d.`
>     SMPD_PORT=`expr ${ID} % 10000 + 20000`
```

### diff lsf/shared/communicatingSubmitFcn.m netbatch/shared/communicatingSubmitFcn.m
```matlab
104c104,107
< jobName = sprintf('Job%d', job.ID);
---
> jobName = sprintf('Job%d-%d', job.ID, round(rand*10000));
> 
> taskId = initializeNetbatch(cluster, environmentProperties.StorageLocation, environmentProperties.JobLocation, jobName);
> machineClass = validatedPropValue(cluster.AdditionalProperties, 'MachineClass', 'char');
112,113c115,116
< additionalSubmitArgs = sprintf('-n %d', environmentProperties.NumberOfTasks);
< dctSchedulerMessage(4, '%s: Requesting %d cores.', currFilename, environmentProperties.NumberOfTasks);
---
> additionalSubmitArgs = sprintf('--parallel slots=%d', environmentProperties.NumberOfTasks+1);
> dctSchedulerMessage(4, '%s: Requesting %d slots.', currFilename, environmentProperties.NumberOfTasks);
115c118
< additionalSubmitArgs = strtrim(sprintf('%s %s', additionalSubmitArgs, commonSubmitArgs));
---
> additionalSubmitArgs = strtrim(sprintf('%s %s', additionalSubmitArgs, commonSubmitArgs))
117,118c120,121
< dctSchedulerMessage(5, '%s: Generating script for job.', currFilename);
---
> dctSchedulerMessage(5, '%s: Generating script for task.', currFilename);
121c124
<     variables, additionalSubmitArgs);
---
>     variables, additionalSubmitArgs, taskId, machineClass);
```

### diff lsf/shared/createSubmitScript.m netbatch/shared/createSubmitScript.m
```matlab
2c2
<     environmentVariables, additionalSubmitArgs, jobArrayString)
---
>     environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString)
8c8
< if nargin < 7
---
> if nargin < 9
30,32d29
< % We will forward all environment variables with this job in the call
< % to bsub. Also forward LANG, as bsub won't do that automatically.
< variablesToForward = [{'LANG'}; environmentVariables(:,1)];
34c31
<     variablesToForward, additionalSubmitArgs, jobArrayString);
---
>     additionalSubmitArgs, taskId, machineClass, jobArrayString);
```

### diff lsf/shared/extractJobId.m netbatch/shared/extractJobId.m
```matlab
6,8c6,8
< % Job <327> is submitted to default queue <normal>.
< jobIDCell = regexp(cmdOut, 'Job <(?<jobID>[0-9]+)>', 'tokens', 'once');
---
> % Your job has been queued (JobID 3588037261, Class @, Queue iil_normal, Slot /admin)
> jobIDCell = regexp(cmdOut, 'JobID ([0-9]+)', 'tokens', 'once');
```

### diff lsf/shared/getCommonSubmitArgs.m netbatch/shared/getCommonSubmitArgs.m
```matlab
20a21,28
> 
> % Class Reservation
> class_reservation = sprintf('--class-reservation cores=%d', cluster.NumThreads);
> memPerCpu = validatedPropValue(ap, 'MemPerCpu', 'double');
> if ~isempty(memPerCpu) && memPerCpu>0
>     class_reservation = sprintf('%s,memory=%d', class_reservation, memPerCpu);
> end
> commonSubmitArgs = strtrim(sprintf('%s %s', commonSubmitArgs, class_reservation));
```

### diff lsf/shared/getJobStateFcn.m netbatch/shared/getJobStateFcn.m
```matlab
35c35,39
< commandToRun = sprintf('bjobs %s', sprintf('%s ', schedulerIDs{:}));
---
> % Required format: "jobid==<number>||jobid==<number2>"
> schedulerIDs = sprintf('jobid==%s||', schedulerIDs{:});
> schedulerIDs(end-1:end) = [];
> feederName = getFeederName();
> commandToRun = sprintf('nbstatus jobs --target %s --format script --fields jobid,status,exitstatus "%s"', feederName, sprintf('%s', schedulerIDs));
60,61c64,65
< function state = iExtractJobState(bjobsOut, numJobs)
< % Function to extract the job state from the output of bjobs
---
> function state = iExtractJobState(nbstatusOut, numSlaves)
> % Function to extract the job state from the output of nbstatus
63,71c67,74
< % How many PEND, PSUSP, USUSP, SSUSP, WAIT
< numPending = numel(regexp(bjobsOut, 'PEND|PSUSP|USUSP|SSUSP|WAIT'));
< % How many RUN strings - UNKWN started running and then comms was lost
< % with the sbatchd process.
< numRunning = numel(regexp(bjobsOut, 'RUN|UNKWN'));
< % How many DONE, EXIT, ZOMBI strings
< numFailed = numel(regexp(bjobsOut, 'EXIT|ZOMBI'));
< % How many DONE
< numFinished = numel(regexp(bjobsOut, 'DONE'));
---
> % How many Waiting jobs
> numPending = numel(regexp(nbstatusOut, 'Wait'));
> % How many Running jobs
> numRunning = numel(regexp(nbstatusOut, 'Run'));
> % How many Failed jobs
> numFailed = numel(regexp(nbstatusOut, 'EXIT|ZOMBI'));
> % How many Completed
> numFinished = numel(regexp(nbstatusOut, 'Comp')) - numel(regexp(nbstatusOut,':'));
75c78
< if numFinished == numJobs
---
> if numFinished == numSlaves && numFinished > 0
```

### diff lsf/shared/getSubmitString.m netbatch/shared/getSubmitString.m
```matlab
2,3c2,3
<     varsToForward, additionalSubmitArgs, jobArrayString)
---
>     additionalSubmitArgs, taskId, machineClass, jobArrayString)
7,10c7,8
< envString = strjoin(varsToForward, ',');
< 
12,13c10
< % "-env" - specifies the environment variables to forward to the workers
---
14a12,13
> %{
> %% RSN: TODO: Add support for JAs later.
17a17
> %}
19,20c19,20
< submitString = sprintf('bsub -J %s -o %s -env "%s" %s %s', ...
<     jobName, quotedLogFile, envString, additionalSubmitArgs, quotedCommand);
---
> feederName = getFeederName();
> submitString = sprintf('nbjob run --properties name=%s --log-file %s --target %s --class "%s" --task %s %s %s', jobName, quotedLogFile, feederName, machineClass, taskId, additionalSubmitArgs, quotedCommand);
```

### diff lsf/shared/independentJobWrapper.sh netbatch/shared/independentJobWrapper.sh
```shell
14a15,16
> : <<EOF
> # RSN: TODO: Add support for JAs later.
19a22
> EOF
```

### diff lsf/shared/independentSubmitFcn.m netbatch/shared/independentSubmitFcn.m
```matlab
97a98,102
> jobName = sprintf('Job%d-%d', job.ID, round(rand*10000));
> 
> taskId = initializeNetbatch(cluster, environmentProperties.StorageLocation, environmentProperties.JobLocation, jobName);
> machineClass = validatedPropValue(cluster.AdditionalProperties, 'MachineClass', 'char');
> 
152c157
<             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, jobArrayString);
---
>             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString);
185c190
<             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs);
---
>             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, taskId, machineClass);
226c231
< useJobArrays = true;
---
> useJobArrays = false;
227a233
> return
243a250
> %% RSN: TODO: Add support for JAs later.
295,296c302,303
<     quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, jobArrayString)
< if nargin < 7
---
>     quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString)
> if nargin < 9
302c309
<     environmentVariables, additionalSubmitArgs, jobArrayString);
---
>     environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString);
```

This following is a _rough_ diff between the LSF shared plugin scripts shipping in R2022b and Netbatch shared plugin scripts.  Any difference simply by name (LSF vs Netbatch) are omitted (e.g., in error messages)

### Key difference in functionality
* Opposite of MATLAB, a task is made up of 1+ jobs
* Netbatch requires that a feeder is started up (via nbfeeder) and then a task file is loaded (via nbtask)
* As of now (Sept 2022), Job Array support has not been added to independentSubmitFcn
* Rather than calling _ssh_ as the MPI launcher, we call _nbjob prun_.  This requires requesting +1 core to the MATLAB job.

### Files only in Netbatch
* Only in R2022b/netbatch/shared/: createTaskConfFile.m
* Only in R2022b/netbatch/shared/: extractTaskId.m
* Only in R2022b/netbatch/shared/: generateNetbatchProfile.m
* Only in R2022b/netbatch/shared/: getFeederName.m
* Only in R2022b/netbatch/shared/: initializeNetbatch.m
* Only in R2022b/netbatch/shared/: parallel_runner.sh

### diff R2022b/lsf/shared/cancelJobFcn.m R2022b/netbatch/shared/cancelJobFcn.m
```matlab
> feederName = getFeederName();
<     commandToRun = sprintf('bkill "%s"', schedulerID);
---
>     commandToRun = sprintf('nbjob remove --target %s %s', feederName, schedulerID);
```

### diff R2022b/lsf/shared/cancelTaskFcn.m R2022b/netbatch/shared/cancelTaskFcn.m
```matlab
> feederName = getFeederName();
< commandToRun = sprintf('bkill "%s"', schedulerID);
---
> commandToRun = sprintf('nbjob remove --target %s %s', feederName, schedulerID);
```

### diff R2022b/lsf/shared/communicatingJobWrapper.sh R2022b/netbatch/shared/communicatingJobWrapper.sh
```shell
< echo -e "The scheduler has allocated the following resources to this job (format is [hostname] [number of processors on host]):\n${LSB_MCPU_HOSTS:?"Host list undefined"}"`
---`
> echo -e "The scheduler has allocated the following resources to this job (format is [hostname] [number of processors on host]):\n${NB_PARALLEL_JOB_HOSTS:?"Host list undefined"}"
> HOSTS=`echo ${NB_PARALLEL_JOB_HOSTS} | tr " " ","`
> export HOSTNAME=`echo ${NB_PARALLEL_JOB_HOSTS} | awk '{print }'`
> 
> # Get dir name of the current script
> DIRNAME='/usr/bin/dirname'
> BASENAME='/bin/basename'
> if [ ! -x "$BASENAME" ]; then
>       BASENAME='/usr/bin/basename'
> fi
> BIN_DIR=`$DIRNAME "${BASH_SOURCE[0]}"`
> 
< CMD="\"${FULL_MPIEXEC}\" -bind-to core ${MPI_VERBOSE} \"${PARALLEL_SERVER_MATLAB_EXE}\" ${PARALLEL_SERVER_MATLAB_ARGS}"
---
> # Override default launcher, ssh, with call to 'nbjob prun'.
> CMD="\"${FULL_MPIEXEC}\" -bind-to core ${MPI_VERBOSE} -launcher-exec ${BIN_DIR}/parallel_runner.sh -hosts ${HOSTS} \"${PARALLEL_SERVER_MATLAB_EXE}\" ${PARALLEL_SERVER_MATLAB_ARGS}"
```

### diff R2022b/lsf/shared/communicatingJobWrapperSmpd.sh R2022b/netbatch/shared/communicatingJobWrapperSmpd.sh
```shell
<     SMPD_PORT=`expr ${LSB_JOBID} % 10000 + 20000`
---
>     ID=`echo ${__NB_JOBID} | cut -f 2 -d.`
>     SMPD_PORT=`expr ${ID} % 10000 + 20000
```

### diff R2022b/lsf/shared/communicatingSubmitFcn.m R2022b/netbatch/shared/communicatingSubmitFcn.m
```matlab
< jobName = sprintf('Job%d', job.ID);
---
> jobName = sprintf('Job%d-%d', job.ID, round(rand*10000));
> 
> taskId = initializeNetbatch(cluster, environmentProperties.StorageLocation, environmentProperties.JobLocation, jobName);
> 
> if isprop(cluster.AdditionalProperties, 'MachineClass') ...
>         && (ischar(cluster.AdditionalProperties.MachineClass) || isstring(cluster.AdditionalProperties.MachineClass))
>     machineClass = cluster.AdditionalProperties.MachineClass;
> else
>     error('parallelexamples:GenericNetbatch:IncorrectArguments', ...
>           'MachineClass must be a character string');
> end
< additionalSubmitArgs = sprintf('-n %d', environmentProperties.NumberOfTasks);
< dctSchedulerMessage(4, '%s: Requesting %d cores.', currFilename, environmentProperties.NumberOfTasks);
---
> additionalSubmitArgs = sprintf('--parallel slots=%d', environmentProperties.NumberOfTasks+1);
> dctSchedulerMessage(4, '%s: Requesting %d slots.', currFilename, environmentProperties.NumberOfTasks);
< dctSchedulerMessage(5, '%s: Generating script for job.', currFilename);
---
> dctSchedulerMessage(5, '%s: Generating script for task.', currFilename);
<     variables, additionalSubmitArgs);
---
>     variables, additionalSubmitArgs, taskId, machineClass);
```

### diff R2022b/lsf/shared/createSubmitScript.m R2022b/netbatch/shared/createSubmitScript.m
```matlab
<     environmentVariables, additionalSubmitArgs, jobArrayString)
---
>     environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString)
<     additionalSubmitArgs, jobArrayString);
---
>     additionalSubmitArgs, taskId, machineClass, jobArrayString);
```

### diff R2022b/lsf/shared/extractJobId.m R2022b/netbatch/shared/extractJobId.m
```matlab
< % Job <327> is submitted to default queue <normal>.
< jobIDCell = regexp(cmdOut, 'Job <(?<jobID>[0-9]+)>', 'tokens', 'once');
---
> % Your job has been queued (JobID 3588037261, Class @, Queue iil_normal, Slot /admin)
> jobIDCell = regexp(cmdOut, 'JobID ([0-9]+)', 'tokens', 'once');
```

### diff -r R2022b/lsf/shared/getCommonSubmitArgs.m R2022b/netbatch/shared/getCommonSubmitArgs.m
```matlab
> % Class Reservation
> class_reservation = sprintf('--class-reservation cores=%d', cluster.NumThreads);
> if isprop(cluster.AdditionalProperties, 'MemPerCpu')
>     memPerCpu = cluster.AdditionalProperties.MemPerCpu;
>     if ~isempty(memPerCpu) && isnumeric(memPerCpu)
>         class_reservation = sprintf('%s,memory=%d', memPerCpu);
>     end
> end
> commonSubmitArgs = strtrim([commonSubmitArgs, ' ' class_reservation]);
```

### diff R2022b/lsf/shared/getJobStateFcn.m R2022b/netbatch/shared/getJobStateFcn.m
```matlab
< commandToRun = sprintf('bjobs %s', sprintf('%s ', schedulerIDs{:}));
---
> ids = sprintf('jobid==%s||', schedulerIDs{:});
> ids(end-1:end) = [];
> feederName = getFeederName();
> commandToRun = sprintf('nbstatus jobs --target %s --format script --fields jobid,status,exitstatus "%s"', feederName, sprintf('%s', ids));
< function state = iExtractJobState(bjobsOut, numJobs)
> function state = iExtractJobState(nbstatusOut, numSlaves)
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
< if numFinished == numJobs
---
> if numFinished == numSlaves && numFinished > 0
```

### diff -r R2022b/lsf/shared/getSubmitString.m R2022b/netbatch/shared/getSubmitString.m
```matlab
<     additionalSubmitArgs, jobArrayString)
---
>     additionalSubmitArgs, taskId, machineClass, jobArrayString)
< submitString = sprintf('bsub -J %s -o %s %s %s', jobName, quotedLogFile, additionalSubmitArgs, quotedCommand);
---
> feederName = getFeederName();
> submitString = sprintf('nbjob run --properties name=%s --log-file %s --target %s --class "%s" --task %s %s %s', jobName, quotedLogFile, feederName, machineClass, taskId, additionalSubmitArgs, quotedCommand);
```

### diff -r R2022b/lsf/shared/independentSubmitFcn.m R2022b/netbatch/shared/independentSubmitFcn.m
```matlab
> jobName = sprintf('Job%d-%d', job.ID, round(rand*10000));
> 
> taskId = initializeNetbatch(cluster, environmentProperties.StorageLocation, environmentProperties.JobLocation, jobName);
> 
> if isprop(cluster.AdditionalProperties, 'MachineClass') ...
>         && (ischar(cluster.AdditionalProperties.MachineClass) || isstring(cluster.AdditionalProperties.MachineClass))
>     machineClass = cluster.AdditionalProperties.MachineClass;
> else
>     error('parallelexamples:GenericNetbatch:IncorrectArguments', ...
>           'MachineClass must be a character string');
> end
<             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, jobArrayString);
---
>             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString);
<             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs);
---
>             quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, taskId, machineClass);
< useJobArrays = true;
---
> useJobArrays = false;
> return
<     quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, jobArrayString)
< if nargin < 7
---
>     quotedLogFile, quotedScriptName, environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString)
> if nargin < 9
<     environmentVariables, additionalSubmitArgs, jobArrayString);
---
>     environmentVariables, additionalSubmitArgs, taskId, machineClass, jobArrayString);
```
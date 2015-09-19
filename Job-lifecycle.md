### Triggering a job
* Simple trigger

        $ laminarc trigger <job>
* A job may be triggered with parameters

        $ laminarc trigger <job> <param1>=<value1> <param2>=<value2>
    The parameters can be arbitrary and will be available as environment variables to all scripts executed throughout the build process

* Trigger a job and wait for its completion

        $ laminarc start <job>
This command will return non-zero if the job failed. It also supports starting multiple jobs in parallel and waiting for them all to complete:

        $ laminarc start job1 job1param=foo job2 job2param=bar

### Environment variables
Laminar exports these variables to your scripts:
* `lBuildNum`
* `lJobName`
* `lResult`
* `lLastResult`
* `lWorkspace`
* `lArchive`

In addition, `$LAMINAR_HOME/cfg/scripts` is prepended to `$PATH`, as a useful place to store helper scripts. For example, you might have a script to send email notifications to the administrator.

Laminar will also export variables in the form `KEY=VALUE` found in these files (in order of increasing precedence):
* `$LAMINAR_HOME/cfg/env`
* `$LAMINAR_HOME/cfg/nodes/$NODE/env`
* `$LAMINAR_HOME/cfg/jobs/$JOB/env`

Finally, variables supplied on the command-line call to `laminarc start` or `laminarc trigger` causing the particular build will be available.

### Job scripts

Laminar will execute the following scripts in order if they exist:
* `$LAMINAR_HOME/cfg/before`
* `$LAMINAR_HOME/cfg/nodes/$NODE/before`
* `$LAMINAR_HOME/cfg/jobs/$JOB/before`
* `$LAMINAR_HOME/cfg/jobs/$JOB/run`
* `$LAMINAR_HOME/cfg/jobs/$JOB/after`
* `$LAMINAR_HOME/cfg/nodes/$NODE/after`
* `$LAMINAR_HOME/cfg/before`

### Workspace

The working directory for the job scripts is `$LAMINAR_HOME/run/$JOB/$NUM`. This directory will be created before the build and removed afterwards (you can disable its deletion by setting `LAMINAR_KEEP_WORKDIR=1` in `/etc/laminar.conf`). Any artefacts of the build you wish to keep should be moved to `$lArchive`, typically in the `$JOB/after` script.

Separately from the working directory, there is a *workspace*. This is `$LAMINAR_HOME/run/$JOB/workspace` and is exposed as `$lWorkspace`. This directory is never cleaned, and is shared between multiple runs of the same job. A job might use this location to store some large seldom-changing dependency. Jobs which won't be executed more than once at a time might use this location to store source code for a build, updating it instead of checking it out afresh each time. *Be very careful not to introduce race conditions when using this feature.*
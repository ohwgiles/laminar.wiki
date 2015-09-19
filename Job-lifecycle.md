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

### Job scripts

Laminar will the following scripts in order if they exist:
* `$LAMINAR_HOME/cfg/before`
    
    Global script running at the start of every job. Great to trigger a notification message:

        #!/bin/bash -e
        DISPLAY=:0 notify-send "Started building $lJobName # $lBuildNum on node $lNode"
Of course, the above example is not very useful on a server. Replace with a command to your favourite IRC instance, Slack bot, or postfix server

* `$LAMINAR_HOME/cfg/nodes/<node>/before`
* `$LAMINAR_HOME/cfg/jobs/<job>/before`
* `$LAMINAR_HOME/cfg/jobs/<job>/run`

    This is the only mandatory script, without which the build will fail. But if it fails early, subsequent scripts will still have a chance to run (possibly to clean up the mess).

* `$LAMINAR_HOME/cfg/jobs/<job>/after`

    Perform any necessary cleanups, and archive any artefacts you wish to keep:
       
        #!/bin/bash -e
        cp libfoo.so $lArchive/

* `$LAMINAR_HOME/cfg/nodes/<node>/after`
* `$LAMINAR_HOME/cfg/before`

   Global finish script. A good place to notify interested parties about the build:

        #!/bin/bash -e
        if [ $lResult != $lLastResult ]; then
         mstmp admin@myserver.com <<<EOF
        From: Build bot laminar@myserver.com
        To: Admin admin@myserver.com
        Subject: Build $lJobName #$lBuildNum : $lResult
        
        Build status for $lJobName changed from $lLastResult to $lResult
        <a href="$lUrl/jobs/$lJobName/$lBuildNum/log">Log output</a>
        EOF
        fi

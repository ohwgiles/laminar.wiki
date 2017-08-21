**This wiki is deprecated. Please see the documentation at http://laminar.ohwgiles.documentup.com**

Laminar is continuous integration with a focus on simplicity and flexibility. Minimal wheels are reinvented.

### Features

* Pure C++ backend with few dependencies
* Highly scriptable
* Filesystem based configuration
* Simple and responsive web frontend

### Concepts

Laminar consists of two binaries: `laminard` is a daemon service that queues, runs and executes jobs, and shows it all on a pretty web based interface, by default at `localhost:8080`. `laminarc` is a command-line client executable that communicates with the server over a configurable interface (by default a unix socket).

Anyone maintaining a continuous integration system is going to have some sysadmin-foo. So no need to patronize you with clumsy web-based configuration interfaces. 

`$LAMINAR_HOME` is a configurable path to a directory (by default `/var/lib/laminar`) that hosts configuration, its database, build workspaces and archives. To create a job named `foo`, just create the directory `$LAMINAR_HOME/cfg/jobs/foo`, and place an executable named `run` (typically a bash script) in this directory. You can of course keep `$LAMINAR_HOME/cfg` under a version control system of your choice.

To trigger a run of `foo`, run `laminarc trigger foo`. You probably want to put this in a cronjob or post-commit hook. `laminarc` can also be used to wait for the completion of an existing job, among other features. This is the intended way for one job to trigger another - calling `laminarc` in the job's `run` script.

When executing your scripts, laminar will export useful environment variables before forking. A non-zero return code fails the build job. 

The web interface listens on `*:8080` by default. You might want to change this, and/or use a reverse proxy in front of it.

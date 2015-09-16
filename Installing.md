Laminar needs a non-privileged user to run as and a place to store its configuration and build artifacts. The supplied systemd service file expects a user named `laminar`. The `/etc/laminar.conf` file specifies `LAMINAR_HOME` as `/var/lib/laminar` by default. It is tidy if the `laminar` user's `HOME` directory matches that:

    $ sudo useradd -md /var/lib/laminar laminar


Edit `/etc/laminar.conf` to set appropriate values for the HTTP and RPC interfaces. The default RPC interface should be fine unless you want to run jobs on external nodes - more about that later
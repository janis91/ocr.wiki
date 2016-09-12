# Welcome to the ocr app wiki
In this wiki everything useful or helpful regarding administration and installation of ocr and ocr environment / deps will be covered.
If you miss something please leave a comment in the issues.

## Usage with Supervisor

This is an example of a Supervisor configuration. Add it to your Supervisor configuration file (E.G. `/etc/supervisord.conf`).

````
    [program:mygearman]
    command=php /path/to/vendor/bin/gearman start --daemon=false
    numprocs=12
    autostart=true
    autorestart=true
````


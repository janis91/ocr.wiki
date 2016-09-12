# Installation
Please install gearman according to the installation instructions on [gearman.org](http://www.gearman.org).
Consider that modern Debian/Ubuntu should have gearman, libgearman and gearman-php as well as gearman-job-server available in the packages by default.
Maybe these are helpful blog entries regarding installation, too: [Installing gearman pecl extension](https://geeksww.com/tutorials/operating_systems/linux/installation/installing_gearman_shared_pecl_extension_for_php_on_debianubuntu_linux.php), [Installing gearman with supervisor](https://yupmin.net/install-gearmand-with-php-supervisor) and [Stackoverflow question regarding installation on Linux](https://stackoverflow.com/questions/13312207/installing-gearman-php-extension-on-debian-6/13653805)

# Configuration / Administration
## Manually usage
In order to have ocr app working, you have to have a running GearmanWorker available.

## Usage with Supervisor
This is an example of a Supervisor configuration. Add it to your Supervisor configuration file (E.G. `/etc/supervisord.conf`).

````
    [program:mygearman]
    command=php /path/to/vendor/bin/gearman start --daemon=false
    numprocs=12
    autostart=true
    autorestart=true
````
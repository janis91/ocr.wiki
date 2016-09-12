# Installation
Please install gearman according to the installation instructions on [gearman.org](http://www.gearman.org).
Consider that modern Debian/Ubuntu should have gearman, libgearman and gearman-php as well as gearman-job-server available in the packages by default.
Maybe these are helpful blog entries regarding installation, too: [Installing gearman pecl extension](https://geeksww.com/tutorials/operating_systems/linux/installation/installing_gearman_shared_pecl_extension_for_php_on_debianubuntu_linux.php), [Installing gearman with supervisor](https://yupmin.net/install-gearmand-with-php-supervisor) and [Stackoverflow question regarding installation on Linux](https://stackoverflow.com/questions/13312207/installing-gearman-php-extension-on-debian-6/13653805)

# Configuration / Administration
## Manually usage
After you have installed all dependencies and the app itself, you will have to get the GearmanWorker running in a seperate process (beside your server / nginx / apache). The worker is located in the *worker* directory of the ocr app directory (*server/apps/ocr/worker*). You have to start the file *GearmanOCRWorker.php* with the *php* command like following:

``php GearmanWorker.php``

The worker and the client (your nextcloud server) are configured for the server address 127.0.0.1 port 4730 (this is the standard configuration for gearman-job-server).

**Please make sure, that you start this command with the user of your webserver (the one that runs nextcloud).**

*Also have in mind that you could use something like a cronjob for reinitialization after restart and `nohup` for executing still after you leave the shell or logout.*

## Usage with Supervisor
This is an example of a Supervisor configuration. Add it to your Supervisor configuration file (E.G. `/etc/supervisord.conf`).

````
    [program:mygearman]
    command=php /path/to/vendor/bin/gearman start --daemon=false
    numprocs=12
    autostart=true
    autorestart=true
````